---
title: Sensor data: predict equipment failure
group: Forward Deployed Engineering
order: 101
---
# Sensor data: predict equipment failure

> Category: Decomposition / data · Difficulty: hard · Company: Palantir · Status: unverified claim · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Terabytes of sensor data from industrial equipment; warn before failures. Design ingestion, features, alerting.

## Solution

### Points

- Clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts.
- Ingestion: streaming + batch backfill, time alignment, sensor dropout/calibration handling, downsampling strategy.
- Model: anomaly detection + supervised on labelled failures; features from windows/FFT; evaluate precision at fixed alert budget.
- Product: alert triage UI with evidence, feedback labels from technicians, threshold tuning per asset class.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is labels are scarce; alert precision decides adoption.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Industrial sensors (terabytes) --> streaming ingestion
                                   + batch backfill
                        |
                        v
Time alignment; dropout/calibration handling; downsampling
                        |
                        v
Features from windows/FFT over labelled failure history
                        |
                        v
Model: anomaly detection + supervised failure prediction
evaluated as precision at a fixed alert budget
                        |
                        v
Alert triage UI with evidence --> technician feedback labels
thresholds tuned per asset class; horizon + costs explicit
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

labels are scarce; alert precision decides adoption

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around labels are scarce; alert precision decides adoption: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to labels are scarce; alert precision decides adoption; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Ingestion: streaming + batch backfill, time alignment, sensor dropout/calibration handling, downsampling strategy. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where labels are scarce; alert precision decides adoption needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Sensor data: predict equipment failure”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is labels are scarce; alert precision decides adoption. I would start by clarify: which failures, warning horizon, cost of false alarm vs missed failure, who acts on alerts. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
