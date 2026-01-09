# Week 13 — Day 3: Real-Time vs Batch Inference

## Goal
Understand when to run inference **online (real-time)** vs **offline (batch)** and how that impacts:
- latency and SLOs
- feature freshness and decision quality
- cost and throughput
- operational complexity

This lab is offline and uses a small simulator.

## Outcome
By the end you will be able to:
- Explain the real-time vs batch tradeoff triangle: **freshness / latency / cost**
- Simulate event-time vs processing-time and quantify “staleness”
- Compare policies:
  - real-time scoring
  - hourly batch scoring
  - daily batch scoring
- Identify which product problems require real-time

## How to Start
Open:
- `infer_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Case Study
**Churn prevention interventions**:
- You can send a retention offer when a user becomes high-risk.
- The offer is effective only if sent within a short window.

---

## Sections / Tasks

### 0 — Simulated world
- Generate user risk that changes over time
- Generate events and timestamps

### 1 — Scoring policies
- Real-time scoring (immediate)
- Batch scoring (e.g., hourly)

### 2 — Evaluate
- Staleness (how old the score is)
- Missed opportunities (effective window missed)
- Compute cost proxy (scoring calls)

### 3 — Decision
- Choose a policy given constraints
- Write a short design rationale

---

## Submission Expectations
- Completed notebook
- Reported metrics for 3 policies
- 2+ design takeaways

## Stretch Problems
- Add backpressure/queueing: batch jobs delayed under load.
- Add monitoring: alert when staleness > threshold.
- Add hybrid: real-time only for high-value users.
