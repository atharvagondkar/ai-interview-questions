---
title: AI feature pricing and unit economics
group: AI Product Manager
order: 28
---
# AI feature pricing and unit economics

> Category: Pricing / economics · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Price an AI copilot add-on for a SaaS product. How do you set price, packaging and usage limits?

## Solution

### Points

- Value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job.
- Cost side: inference per active seat varies 100× between light/heavy users — fair-use caps, pooled credits, model routing to protect margin.
- Packaging: include in top tier to defend against competitors vs add-on for revenue; decide by churn/expansion evidence.
- Watch: gross margin per cohort, power-user concentration, downgrade behaviour when caps bite.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “AI feature pricing and unit economics”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — price on value, cap on cost variance — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical: copilot saves 4 hrs/mo at ₹800/hr loaded = ₹3,200 value; price ₹999/seat, inference cost ₹180 median / ₹1,400 p95 — caps + routing keep p95 margin positive.

## Diagram

```text
Value: hours saved / tasks per seat vs human cost
        |
        v
Price as % of value  <-- packaging: top tier vs add-on
        |
        v
Cost: inference per active seat (light vs heavy: 100x)
        |
        v
Fair-use caps + pooled credits + model routing
        |
        v
Watch: gross margin/cohort, power-user concentration,
       downgrades when caps bite
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

price on value, cap on cost variance

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Cost side: inference per active seat varies 100× between light/heavy users — fair-use caps, pooled credits, model routing to protect margin. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Packaging: include in top tier to defend against competitors vs add-on for revenue; decide by churn/expansion evidence. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around price on value, cap on cost variance: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove price on value, cap on cost variance, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “AI feature pricing and unit economics”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is price on value, cap on cost variance. I would start by value metric: hours saved / tasks completed per seat; price as % of value, benchmarked against human cost of the job. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
