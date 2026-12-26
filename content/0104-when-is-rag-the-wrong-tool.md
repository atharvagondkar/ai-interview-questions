---
title: When is RAG the wrong tool?
group: Forward Deployed Engineering
order: 104
---
# When is RAG the wrong tool?

> Category: Applied AI judgement · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A customer insists on RAG. When is RAG the wrong tool, and what do you propose instead?

## Solution

### Points

- Wrong when: data is structured (use SQL/analytics), corpus tiny (long context), behaviour/format issue (fine-tune/prompt), exact-match/compliance lookup (deterministic search).
- Diagnose failure mode first: knowledge, reasoning, format, freshness, permissions — each has a different fix.
- Propose alternative with eval comparison on their cases; let evidence persuade, not architecture fashion.
- Cost/latency/maintenance of RAG (indexing pipeline forever) stated honestly.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is matching technique to problem shape.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer insists on RAG --> diagnose failure class first
        |
        +-- structured data ------> SQL / analytics
        +-- tiny corpus ----------> long context
        +-- behaviour/format -----> prompt or fine-tune
        +-- exact-match lookup ---> deterministic search
        +-- private/fresh facts --> RAG (citations needed)
                        |
                        v
Eval each candidate on the customer's own cases
                        |
                        v
State RAG's forever cost: indexing pipeline + maintenance
```

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

matching technique to problem shape

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to matching technique to problem shape; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Diagnose failure mode first: knowledge, reasoning, format, freshness, permissions — each has a different fix. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Propose alternative with eval comparison on their cases; let evidence persuade, not architecture fashion. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around matching technique to problem shape: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where matching technique to problem shape needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “When is RAG the wrong tool?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is matching technique to problem shape. I would start by wrong when: data is structured (use SQL/analytics), corpus tiny (long context), behaviour/format issue (fine-tune/prompt), exact-match/compliance lookup (deterministic search). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
