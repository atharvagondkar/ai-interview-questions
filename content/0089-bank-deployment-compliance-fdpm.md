---
title: Bank deployment compliance (FDPM)
group: Forward Deployed PM
order: 89
---
# Bank deployment compliance (FDPM)

> Category: Fintech / deployment · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy an AI assistant inside a retail bank. Stakeholders, controls and rollout sequence?

## Solution

### Points

- Stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early.
- Controls: model inventory/validation, data lineage, PII handling, human accountability per decision type, record retention.
- Rollout: internal staff assist → supervised customer-facing narrow intents → expand on evidence; regulator-ready documentation throughout.
- Metrics: resolution, complaint rate, vulnerable-customer handling, audit findings — quality over deflection.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is regulator, risk and audit are users too.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Stakeholders mapped first: business | risk/compliance
model risk | infosec | audit | works council if relevant
                        |
                        v
Controls: model inventory/validation, data lineage
PII handling, human accountability, record retention
                        |
                        v
Stage 1: internal staff assist
                        |
                        v
Stage 2: supervised customer-facing, narrow intents
                        |
                        v
Stage 3: expand on evidence; regulator-ready docs throughout
Metrics: resolution, complaints, vulnerable-customer handling
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

regulator, risk and audit are users too

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Rollout: internal staff assist → supervised customer-facing narrow intents → expand on evidence; regulator-ready documentation throughout. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around regulator, risk and audit are users too: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to regulator, risk and audit are users too; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove regulator, risk and audit are users too and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Bank deployment compliance (FDPM)”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is regulator, risk and audit are users too. I would start by stakeholders: business, risk/compliance, model risk, infosec, audit, works council/union where relevant — map approval gates early. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
