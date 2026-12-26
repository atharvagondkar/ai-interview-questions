---
title: Detecting RAG quality degradation at an account
group: Forward Deployed PM
order: 68
---
# Detecting RAG quality degradation at an account

> Category: Evals / RAG · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A customer's RAG assistant 'feels worse' this month. How do you detect, prove and fix degradation on their data?

## Solution

### Points

- Instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly.
- Golden set from their real questions; run on every index/model/prompt change; slice by department/doc type.
- Causes: stale/duplicated docs, permission changes, embedding/index migration, model version drift, query mix shift.
- Fix + prove: root cause, remediation, before/after eval report to customer; add regression gate so it cannot silently recur.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is account-level evals on their golden set, drift detection.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Signals: acceptance | regeneration | escalation
         citation clicks | weekly sampled human grades
                        |
                        v
Golden set (real questions, sliced by dept/doc type)
   run on every index/model/prompt change
                        |
                        v
Degradation confirmed? --no--> query-mix / perception check
        | yes
        v
Cause: stale or duplicate docs | permission change
       embedding/index migration | model drift | mix shift
                        |
                        v
Fix --> before/after eval report --> regression gate
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

account-level evals on their golden set, drift detection

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Causes: stale/duplicated docs, permission changes, embedding/index migration, model version drift, query mix shift. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around account-level evals on their golden set, drift detection: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to account-level evals on their golden set, drift detection; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove account-level evals on their golden set, drift detection and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Detecting RAG quality degradation at an account”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is account-level evals on their golden set, drift detection. I would start by instrument: answer acceptance, regeneration, escalation, citation click-through, sampled human grading weekly. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
