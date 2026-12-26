---
title: Adoption diagnosis at a strategic account
group: Forward Deployed PM
order: 65
---
# Adoption diagnosis at a strategic account

> Category: Adoption · Difficulty: hard · Company: — · Status: practice-style · Sourcename: ProductInterview — forward deployed PM interview guide

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A strategic account bought your AI product; licences are deployed but weekly usage is 8%. Diagnose and fix adoption in 30 days.

## Solution

### Points

- Segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions.
- Hypotheses: wrong workflow fit, slow/wrong answers on their data, no champion, fear of looking incompetent, access/permissions friction.
- Fix by cause: embed in existing tool, fix top-20 failing queries, champion enablement + office hours, exec comms tied to team goals.
- Metric: weekly active operators in target workflow + task success; report to sponsor with before/after and next wedge.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is usage failure is usually workflow, trust or champion failure — find which.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Licences deployed, weekly usage 8%
        |
        v
Segment by team/role/workflow --> shadow real work
        |                              |
        v                              v
Non-users interviewed          Power users interviewed
        +--------------+---------------+
                       v
Cause? fit | answer quality | champion | access | trust
                       |
        +--------------+---------------+
        v              v               v
Embed in tool    Fix top-20 queries  Champions+office hrs
        +--------------+---------------+
                       v
Weekly active operators + task success --> sponsor report
```

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

usage failure is usually workflow, trust or champion failure — find which

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to usage failure is usually workflow, trust or champion failure — find which; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Hypotheses: wrong workflow fit, slow/wrong answers on their data, no champion, fear of looking incompetent, access/permissions friction. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Fix by cause: embed in existing tool, fix top-20 failing queries, champion enablement + office hours, exec comms tied to team goals. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove usage failure is usually workflow, trust or champion failure — find which and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Adoption diagnosis at a strategic account”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is usage failure is usually workflow, trust or champion failure — find which. I would start by segment usage by team/role/workflow; interview non-users and power users separately; watch real work, don't survey opinions. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
