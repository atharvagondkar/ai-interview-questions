---
title: Insurer with 30M claims, regulated
group: Forward Deployed Engineering
order: 112
---
# Insurer with 30M claims, regulated

> Category: Fintech/insurance deployment · Difficulty: very hard · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design AI claims triage for an insurer processing 30M claims under regulation. Architecture and controls?

## Solution

### Points

- Triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk.
- Controls: decision audit trail, explainability for denials, bias testing across protected groups, regulator reporting.
- Scale: batch + streaming ingestion, document understanding pipeline, cost per claim budget, peak (catastrophe) surge plan.
- Evals: historical adjudicated claims, overturn/appeal rate as ground truth, drift monitoring.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is scale + regulation + auditability together.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical: 30M claims/yr ≈ 82k/day. If 40% auto-triaged saving 15 min each at ₹600/hr loaded → ~₹49L/day gross saving — sensitivity is auto-rate at fixed overturn rate, which is why thresholds are conservative.

## Diagram

```text
30M claims: batch + streaming ingestion
                        |
                        v
Document understanding pipeline (cost/claim budget)
                        |
                        v
Triage by value/risk thresholds
   +--------------+---------------+---------------+
   v              v               v
Auto-approve   Adjuster-assist  Human-only
low-risk       medium           complex/contested
   +--------------+---------------+---------------+
                        |
                        v
Audit trail; explainable denials; bias testing by group
appeal/overturn rate = ground truth; surge plan for peaks
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

scale + regulation + auditability together

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Controls: decision audit trail, explainability for denials, bias testing across protected groups, regulator reporting. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Scale: batch + streaming ingestion, document understanding pipeline, cost per claim budget, peak (catastrophe) surge plan. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around scale + regulation + auditability together: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where scale + regulation + auditability together needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Insurer with 30M claims, regulated”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is scale + regulation + auditability together. I would start by triage tiers: auto-approve low-risk/simple, assist adjusters on medium, human-only complex/contested; thresholds by value/risk. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
