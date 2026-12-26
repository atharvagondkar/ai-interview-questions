---
title: Sync employee systems into one product
group: Forward Deployed Engineering
order: 97
---
# Sync employee systems into one product

> Category: Decomposition · Difficulty: medium · Company: Palantir · Status: single report · Sourcename: Open-FDE — FDE interview question bank

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A company has employee data scattered across HR, IT and project systems. Design a product that syncs them into one usable view.

## Solution

### Points

- Clarify users/decisions: who looks up what, how often, what breaks today (onboarding, access, org charts).
- Entities + identity resolution: employee ID mapping across systems, conflict rules, survivorship per field.
- Sync design: CDC/batch per source, schema drift handling, data quality checks, lineage per field.
- MVP: read-only unified profile + search; write-back later with ownership rules. Pilot with one department.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is identity resolution and source-of-truth decisions.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
HR system ----+   IT system ----+   Project system ----+
              |                 |                     |
              v                 v                     v
        Source adapters: CDC or batch per source
                        |
                        v
Identity resolution: employee ID mapping across systems
conflict rules + survivorship decided per field
                        |
                        v
Schema-drift handling + data-quality checks + lineage
                        |
                        v
MVP: read-only unified profile + search (one dept pilot)
Write-back later, only with field ownership rules
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

identity resolution and source-of-truth decisions

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to identity resolution and source-of-truth decisions; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Entities + identity resolution: employee ID mapping across systems, conflict rules, survivorship per field. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Sync design: CDC/batch per source, schema drift handling, data quality checks, lineage per field. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around identity resolution and source-of-truth decisions: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where identity resolution and source-of-truth decisions needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Sync employee systems into one product”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is identity resolution and source-of-truth decisions. I would start by clarify users/decisions: who looks up what, how often, what breaks today (onboarding, access, org charts). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
