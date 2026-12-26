---
title: Pilot-to-production success criteria
group: Forward Deployed PM
order: 77
---
# Pilot-to-production success criteria

> Category: Pilot design · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Define success criteria for a 6-week pilot that both sides will accept as the production decision gate.

## Solution

### Points

- Baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget.
- Representative users and real workload — no cherry-picked champions or synthetic tasks.
- Decision meeting pre-scheduled with go/no-go/extend options and pricing for production agreed in principle.
- Instrumentation from day one; weekly readouts so the final result is never a surprise.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is criteria agreed before the pilot, measured on real work.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Baseline measured (task success, time, quality, adoption)
                        |
                        v
6-week pilot: representative users, real workload
              instrumentation from day one
                        |
                        v
Weekly readouts (final result is never a surprise)
                        |
                        v
Pre-scheduled decision meeting
        +---------------+---------------+
        v               v               v
       GO            EXTEND           NO-GO
 production      new gate date     stop, evidence kept
 pricing agreed in principle before the pilot starts
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

criteria agreed before the pilot, measured on real work

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around criteria agreed before the pilot, measured on real work: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to criteria agreed before the pilot, measured on real work; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Representative users and real workload — no cherry-picked champions or synthetic tasks. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove criteria agreed before the pilot, measured on real work and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Pilot-to-production success criteria”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is criteria agreed before the pilot, measured on real work. I would start by baseline + target per metric: task success, time saved, quality grade, adoption in pilot cohort, error budget. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
