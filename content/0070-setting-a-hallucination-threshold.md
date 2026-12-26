---
title: Setting a hallucination threshold
group: Forward Deployed PM
order: 70
---
# Setting a hallucination threshold

> Category: Trust / evals · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer demands 'zero hallucinations' before rollout. How do you set a threshold and contract around it?

## Solution

### Points

- Reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set.
- Thresholds per use case: internal draft tolerates more than customer-facing or regulated output; abstention/'I don't know' counts as success.
- Containment: citations required, confidence-based routing to human, sampling QA in production with agreed error budget.
- Contract: SLA on measured rate + remediation process, not absolute zero — explain why zero promises are a red flag.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is zero is not achievable; bounded, measured, contained is.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
'Zero hallucinations' demand
            |
            v
Define classes: unsupported claim | wrong citation | stale fact
            |
            v
Measure each class + severity on customer golden set
            |
            v
Threshold by use case: internal draft < customer-facing
                       < regulated output
            |
            v
Containment: citations required + confidence routing
             abstention counts as success + sampled QA
            |
            v
Contract: SLA on measured rate + remediation, not zero
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

zero is not achievable; bounded, measured, contained is

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around zero is not achievable; bounded, measured, contained is: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to zero is not achievable; bounded, measured, contained is; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Thresholds per use case: internal draft tolerates more than customer-facing or regulated output; abstention/'I don't know' counts as success. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove zero is not achievable; bounded, measured, contained is and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Setting a hallucination threshold”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is zero is not achievable; bounded, measured, contained is. I would start by reframe: define hallucination classes (unsupported claim, wrong citation, stale fact) with severity; measure each on their golden set. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
