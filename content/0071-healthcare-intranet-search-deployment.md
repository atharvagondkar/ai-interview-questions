---
title: Healthcare intranet search deployment
group: Forward Deployed PM
order: 71
---
# Healthcare intranet search deployment

> Category: Deployment case · Difficulty: very hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Deploy AI search over a hospital network's intranet: connectors, permissions, 30-day adoption plan, refusal behaviour. (Practice scenario — not an official company case.)

## Solution

### Points

- Connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review.
- Permissions: ACLs mirrored from source, tested with negative cases (user must NOT find restricted docs); audit every query.
- Refusals: no patient-specific advice, no PHI in answers beyond requester's access, clear escalation to clinical resources.
- 30-day adoption: two pilot departments, champion nurses/admins, top-50 questions eval, weekly quality report to governance.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is permissions and clinical safety dominate the design.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Phase 1 connectors        Phase 2             Phase 3
policies/protocols  -->   wikis/tickets  -->  clinical systems
(low PHI risk)                              (separate review)
        |
        v
Index with source ACLs mirrored per document
        |
        v
Staff query --> permission filter --> AI search answer
        |              |
        |              +--> restricted doc: never surfaced
        v
Refuse: patient-specific advice / PHI beyond access
        |
        v
Audit every query; 2 pilot depts; top-50 eval; weekly report
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

permissions and clinical safety dominate the design

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around permissions and clinical safety dominate the design: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to permissions and clinical safety dominate the design; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Permissions: ACLs mirrored from source, tested with negative cases (user must NOT find restricted docs); audit every query. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Refusals: no patient-specific advice, no PHI in answers beyond requester's access, clear escalation to clinical resources. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove permissions and clinical safety dominate the design and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Healthcare intranet search deployment”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is permissions and clinical safety dominate the design. I would start by connectors phased: policies/protocols first (high value, low PHI risk), then wikis/tickets; clinical systems later with separate review. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
