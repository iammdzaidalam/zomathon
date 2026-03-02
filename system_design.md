# System Design & Production Readiness: CSAO Recommender

## 1. End-to-End Architecture (Offline + Online)
To meet the <300ms latency constraint while maintaining high precision, our system uses a decoupled architecture.

### Offline Layer
*   **Data Ingestion:** Batch ingestion of clickstream data, menu updates, and order history into a centralized lake.
*   **Feature Computation:** Daily Spark jobs compute user-affinity vectors, item popularity scores, and restaurant performance metrics.
*   **Model Training:** Retrains the Logistic Regression ranker on a weekly basis using temporal splits to prevent data leakage.
*   **Feature Store Materialization:** Precomputed features are pushed into an **Online Feature Store (e.g., Redis)** for millisecond retrieval.
*   **Model Registry:** Stores versioned weights and schema definitions for the ranker.

### Online Layer
*   **Cart Event Trigger:** Cart updates trigger a recommendation request.
*   **Candidate Generation Service:** Filters the 12k+ items down to <100 relevant candidates using heuristics (same restaurant, category gaps, availability).
*   **Real-time Feature Fetching:** Fetches user profiles and item stats from the Feature Store.
*   **Ranking Service:** Scores the ~100 candidates using the versioned model.
*   **Post-processing:** Removes items already in the cart, applies business rules (e.g., minimum rating > 3.0), and sorts by probability.
*   **Top-K Delivery:** Returns the ranked Top-10 list to the UI.

> [!IMPORTANT]
> **Candidate Generation** is critical for latency control. Scoring 12,000 items in real-time is computationally expensive; narrowing the candidate pool ensures the ranker remains sub-20ms.

---

## 2. Real-Time Request Flow
1.  **Input Payload:** `user_id`, `restaurant_id`, `current_cart_items`, `timestamp`, `location`.
2.  **Contextual Logic:** Computes `is_rush` (peak hour) and identifies missing categories (e.g., "Biryani in cart, missing Salan/Coke").
3.  **Scoring Flow:** Candidates are retrieved -> Features are merged -> LogReg model outputs P(accept).
4.  **Response Format:**
    ```json
    {
      "session_id": "xyz-123",
      "recommendations": [
        {"item_id": 45, "score": 0.082, "name": "Coke 250ml"},
        {"item_id": 12, "score": 0.075, "name": "Salan"}
      ],
      "latency_ms": 145
    }
    ```

---

## 3. Latency Budget Table
| Component | p95 Latency (ms) | Responsibility |
| :--- | :--- | :--- |
| Candidate Gen | 40ms | Retrieval from local restaurant cache |
| Feature Store | 60ms | Multi-get for User & Item features |
| ML Ranker | 20ms | Logistic Regression scoring (~100 items) |
| Post-processing | 15ms | Business/Availability filters |
| Overhead/Network | 40ms | Ingress/Egress & Serialization |
| **Total** | **175ms** | **Well within 300ms budget** |

---

## 4. Scalability Design
*   **Horizontal Scaling:** Stateless Ranking and Candidate services deployed on K8s clusters with autoscaling based on QPS.
*   **Low-Latency Store:** Redis cluster for ephemeral user session state and precomputed popularity priors.
*   **Million-Order Handling:** Millions of requests are distributed via Load Balancers (LBs) to regional clusters, ensuring data locality for city-specific features.

---

## 5. Feature Store Design
*   **Offline Store:** Data Lake for historical training.
*   **Online Store:** Redis for real-time serving.
*   **Precomputed Features:** `user_segment`, `restaurant_rating`, `base_popularity`.
*   **Real-time Computed:** `cart_value`, `cart_item_count`, `gap_meal_flags` (calculated on-the-fly from request payload).

---

## 6. Model Deployment Strategy
*   **Versioning:** Every model is versioned in the registry (e.g., `csao_v2.1`).
*   **Shadow Deployment:** New models run in parallel with the production model, logging scores to check NDCG without impacting users.
*   **Canary Release:** Incremental rollout (1% -> 10% -> 100%) monitoring for error rates and C2O drop-offs.
*   **Inference Optimization:** Only scoring the top 50-100 candidates from the generator.

---

## 7. Benchmarking & Monitoring Plan
*   **Offline:** NDCG@10, Hit@10, and AUC per segment/mealtime.
*   **Online (Operational):**
    *   **p95 Latency**: Target < 300ms.
    *   **Throughput**: QPS handling during peak dinner hours.
    *   **Feature Missingness**: Monitoring % of requests using default/fallback features.
*   **Drift Detection:** Monitoring prediction distribution to catch changes in user behavior or menu shifts.

---

## 8. Direct Business Metric Linkage
*   **CSAO Attach Rate:** Improved through NDCG optimization (**+35.6%** lift offline).
*   **AOV:** Incremental additions driven by "gap-filler" logic.
*   **C2O Guardrail:** Ensuring recommendations are non-intrusive and fast, protecting checkout completion rates.

---

## 🏁 Why this fits the Food Delivery CSAO Case
In food delivery, the **sequence of cart updates** is the strongest signal of intent. Our design treats the cart as an **evolving state**, efficiently re-ranking the Top-10 in milliseconds whenever a user adds or removes an item, transforming a sparse selection problem into a high-precision meal completion experience.
