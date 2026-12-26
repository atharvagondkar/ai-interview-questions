---
title: Portfolio capacity across accounts
group: Forward Deployed PM
order: 83
---
# Portfolio capacity across accounts

> Category: Prioritisation · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You support 6 accounts with 2 deployment engineers. How do you allocate and say no internally?

## Solution

### Points

- Tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps.
- Productise repeated work (connectors, eval templates, playbooks) to cut per-account effort.
- Internal no: show trade-off matrix to leadership — account X delay vs account Y churn risk, in revenue terms.
- Protect slack for incidents; a fully allocated deployment team is a churn machine.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is capacity allocation by value and risk.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
6 accounts, 2 deployment engineers
                        |
                        v
Tier accounts: strategic/expansion | stable | at-risk
                        |
                        v
Allocate eng time by tier with explicit % caps
                        |
                        v
Productise repeats: connectors, eval templates, playbooks
                        |
                        v
Internal 'no' via trade-off matrix for leadership
   account X delay vs account Y churn risk (revenue terms)
                        |
                        v
Reserve slack for incidents (never 100% allocated)
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

capacity allocation by value and risk

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Internal no: show trade-off matrix to leadership — account X delay vs account Y churn risk, in revenue terms. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around capacity allocation by value and risk: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to capacity allocation by value and risk; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Productise repeated work (connectors, eval templates, playbooks) to cut per-account effort. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove capacity allocation by value and risk and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Portfolio capacity across accounts”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is capacity allocation by value and risk. I would start by tier accounts: strategic/expansion, stable, at-risk; allocate eng time by tier with explicit % caps. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
