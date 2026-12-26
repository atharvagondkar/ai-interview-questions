---
title: Can we trust the LLM judge?
group: Forward Deployed Engineering
order: 108
---
# Can we trust the LLM judge?

> Category: Evals · Difficulty: hard · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Team wants LLM-as-judge to grade outputs at scale. How do you validate trust in the judge?

## Solution

### Points

- Human-labelled calibration set; measure judge-human agreement (and bias: length, position, self-preference) per slice.
- Rubric design: decomposed criteria, examples, forced justification before score; ensemble/different-family judge.
- Ongoing: sample human audit of judge scores, drift checks after model changes, disagreement review queue.
- Use judge for ranking/regression, humans for launch decisions on high-stakes slices.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is judge calibration against human labels, per slice.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Human-labelled calibration set
                        |
                        v
LLM judge scores outputs (decomposed rubric,
justification forced before the score)
                        |
                        v
Agreement vs humans per slice; bias checks:
length | position | self-preference
                        |
                        v
Ensemble / different-family judge if bias persists
                        |
                        v
Ongoing: human audit sample, drift checks on model change
Judge ranks/regresses; humans decide high-stakes launches
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

judge calibration against human labels, per slice

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around judge calibration against human labels, per slice: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Human-labelled calibration set; measure judge-human agreement (and bias: length, position, self-preference) per slice. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to judge calibration against human labels, per slice; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Rubric design: decomposed criteria, examples, forced justification before score; ensemble/different-family judge. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where judge calibration against human labels, per slice needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Can we trust the LLM judge?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is judge calibration against human labels, per slice. I would start by human-labelled calibration set; measure judge-human agreement (and bias: length, position, self-preference) per slice. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
