---
title: 10× capability at 10× cost
group: AI Product Manager
order: 9
---
# 10× capability at 10× cost

> Category: AI strategy / economics · Difficulty: hard · Company: Not named in source · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A new model is 10× more capable but 10× more expensive per query. Where do you deploy it, where not, and how do you price it?

## Solution

### Points

- Segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models.
- Cascade/router design: small model first, escalate on low confidence or complexity signals; measure escalation rate and quality lift per rupee.
- Pricing: tier by outcome/task, not tokens, for end users; usage caps and caching to bound COGS; watch gross margin per cohort.
- Eval: quality gain must be measured on your golden set — 10× capability on benchmarks may be 1.1× on your tasks.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “10× capability at 10× cost”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — routing by value per query, not capability worship — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical: 1M queries/day, small model ₹0.08/query vs big ₹0.80. Routing 5% to big = ₹40k+₹76k ≈ ₹1.16L/day vs ₹8L all-big — router quality is the margin.

## Diagram

```text
Incoming query
      |
      v
[Router: value / stakes / complexity / confidence]
      |                              |
      v                              v
[Small model: classify,       [10x model: legal, medical,
 extract, format]              code, finance reasoning]
      |                              |
      +--- low confidence escalate --+
      |
      v
Quality lift on golden set per rupee; price by outcome/task
Caps + caching bound COGS; margin watched per cohort
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

routing by value per query, not capability worship

## Follow Up Chain

- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Pricing: tier by outcome/task, not tokens, for end users; usage caps and caching to bound COGS; watch gross margin per cohort. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around routing by value per query, not capability worship: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to routing by value per query, not capability worship; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Cascade/router design: small model first, escalate on low confidence or complexity signals; measure escalation rate and quality lift per rupee. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove routing by value per query, not capability worship, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “10× capability at 10× cost”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is routing by value per query, not capability worship. I would start by segment queries by value: high-stakes reasoning (legal, medical, code, finance) gets the big model; classification/extraction/formatting stays on small models. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
