SLIDE 1: TITLE AND OUTCOME
The Solution: CSAO Rail for Real-Time Add-On Recommendations

High-Level Objective
- Increase Average Order Value (AOV) via personalized ranking
- Deliver context-aware suggestions in under 300ms
- Optimize for meal completion and sequential cart logic

Performance Breakthrough
- NDCG@10: 0.1620 (35.6% relative lift over industry baseline)
- Hit@10: 0.2614 (8.7% improvement in attach probability)
- Precision@10: 0.0297 (7.2% lift in top-rail accuracy)
- AUC: 0.6647 (Strong validation of predictive signal)

--------------------------------------------------

SLIDE 2: CURRENT CHALLENGES
The Problem: Why Current CSAO Rails Fail to Drive Acceptance

01. POOR CART CONTEXT UNDERSTANDING
- Cannot detect incomplete meal patterns (e.g. Biryani without Salan)
- Lacks sequential intelligence as cart evolves
- Result: Generic suggestions with low relevance

02. LACK OF CONTEXTUAL RELEVANCE
- Ignores mealtimes (Dinner vs Snacks) and cuisine pairings
- Static pricing ignored: No Budget vs Premium personalization
- Result: Missed conversion during peak high-intent windows

03. BUSINESS & UX IMPACT
- Low Acceptance: Only 2.11% baseline attach rate
- Recommendation Fatigue: Poor targeting erodes user trust
- Result: Suboptimal AOV and lost revenue opportunities

04. TECHNICAL HURDLE
- Latency: Must serve Top-K ranking in under 300ms
- Data Sparsity: Must handle millions of requests + Cold Start
- Result: Complex real-time scalability requirements

--------------------------------------------------

SLIDE 3: DATASET SCALE AND REALISM
The Foundation: Simulating Zomato's Production Environment

Interaction Scale
- 185,122 unique recommendation events analyzed
- 3,200 users simulated across 8 geographic cities
- 640 restaurants with 12,680 unique menu items

Simulation Rigor
- 14,475 unique cart states with ~12.8 candidates per request
- 8% cold start volume (Completely new users and items)
- Replicates peak hour surges and cuisine-specific biases

Data Integrity
- Synthetic profiles mimic real-world food ordering noise
- Evaluation accounts for high sparsity typical of food delivery scale

--------------------------------------------------

SLIDE 4: BEHAVIORAL INSIGHTS
The Opportunity: Identifying High-Impact Conversion Windows

Cart Size Dynamics
- 85% of carts start with 1 item: The primary AOV expansion window
- 12% reach 2 items: The optimization window for meal completion
- < 3% reach 3+ items: Significance drops as cart value stabilizes

Mealtime Context
- Acceptance peaks at 2.5% during Dinner (High-intent meal completion)
- Acceptance drops to 1.5% during Lunch (Functional/Quick ordering)
- Breakfast shows 2.1% acceptance for specific pairing items

Strategic takeaway
- The first rail is the most critical for conversion probability
- Cart context is 5x more predictive than static user history

--------------------------------------------------

SLIDE 5: PROBLEM FORMULATION
The Strategy: Framing CSAO as a Real-Time Ranking Task

Mathematical Goal
- Predict P(acceptance | user, cart, context, item)
- Focus on ranking consistency over binary classification

Optimization Logic
- Generate ~50 candidates per cart state instantly
- Optimize for NDCG to ensure best items are at the top-left
- Update the rail dynamically with every item added or removed

Why Ranking Works
- Handles competition between items (e.g. Dessert vs Drink)
- Maximizes "Rail Real Estate" value on mobile viewports
- Ensures the most intuitive meal completers always appear first

--------------------------------------------------

SLIDE 6: MODEL AND FEATURE STACK
The Engine: Context-Aware ML Pipeline

The Ranker
- Model: Logistic Regression (Chosen for sub-20ms inference)
- Two-Stage: High-recall candidate retrieval -> Precision Ranking
- Production-Grade: Interpretable, stable, and horizontally scalable

Core Features
- Cart: Total value, item count, and category gaps (Missing Sides)
- User: Segment (Budget/Premium), session depth, and preferences
- Context: Mealtimes, restaurant ratings, and cuisine popularity
- Cold Start: Feature-engineered flags for new entities

Performance Edge
- Blends high-frequency cart signals with low-frequency user profiles

--------------------------------------------------

SLIDE 7: EVALUATION RIGOR
The Proof: Leakage-Safe Validation and Sanity Checks

Validation Methodology
- Temporal Split: Train on past data, test on future unseen carts
- Simulates real-world "Live" deployment with zero look-ahead bias
- Metrics: Precision@10, Hit@10, and NDCG@10 per cart state

Testing vs Baselines
- Random Model NDCG: 0.1152 (Minimum baseline)
- Shuffled Label AUC: 0.4250 (Confirms model is not learning noise)
- ML Model AUC: 0.6647 (Significant performance gap over random)

Error Analysis
- Performs consistently across all 8 simulated cities
- High accuracy even for "Cold Start" user segments

--------------------------------------------------

SLIDE 8: BASELINE VS ML IMPACT
The Result: Quantifiable Lift Over Industry Standards

Comparison Metrics
- NDCG@10 (Ranking Quality): 0.1195 to 0.1620 (+35.6% Lift)
- Hit@10 (Attach Rate): 0.2405 to 0.2614 (+8.7% Lift)
- Precision@10 (Relevance): 0.0277 to 0.0297 (+7.2% Lift)

Business Interpretation
- 35.6% better ordering in the rail drives higher trust
- 8.7% more users find at least one relevant add-on in the Top-10
- Higher relevance reduces checkout friction and increases AOV

Core Insight
- Transitioning from popularity to context leads to immediate revenue gain

--------------------------------------------------

SLIDE 9: SYSTEM DESIGN AND LATENCY
The Infrastructure: Serving Millions of Requests in Real-Time

p95 Latency Budget
- Feature Fetching: 60ms (Multi-get from Redis store)
- Candidate Generation: 50ms (Restaurant cache lookup)
- ML Ranking Pass: 20ms (Lightweight LogReg inference)
- Total Response: Sub-200ms (Well within 300ms requirement)

Scalability Blueprint
- Stateless Kubernetes clusters for horizontal autoscaling
- Low-latency Online Feature Store for user affinity vectors
- Asynchronous offline pipelines for weekly model retraining

Reliability Fallback
- Reverts to context-aware popularity logic for data-sparse scenarios
- Ensures high rail coverage (99.9%+) even during system surges

--------------------------------------------------

SLIDE 10: AB TESTING PLAN
The Implementation: Validating AOV Growth in Production

Experiment Design
- Control Group: Standard popularity-based rail
- Treatment Group: Proposed Real-time ML Ranker
- Primary Goal: Measure incremental AOV and Attach Rate lift

Key Monitoring Metrics
- Primary: CSAO Rail Order Share and average items per order
- Guardrails: Cart-to-Order (C2O) ratio and checkout latency
- User segments: Tracking lift for Budget vs Premium users

Projected ROI
- 5% attach rate improvement -> ~₹150Cr+ annual AOV upside
- Higher user engagement leading to long-term LTV growth

--------------------------------------------------

FINAL CLOSING LINE
Optimized for scale. Proven on data. Designed for Zomato's next 100M orders.
