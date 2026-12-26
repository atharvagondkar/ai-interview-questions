---
title: How do you use AI day to day?
group: AI Product Manager
order: 19
---
# How do you use AI day to day?

> Category: Behavioural / AI fluency · Difficulty: medium · Company: Reported across many loops · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

How do you personally use AI in your work every day? Give concrete workflows, and where you deliberately do not use it.

## Solution

### Points

- Concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe.
- Judgement: verification habits (source-checking, evals on your own outputs), where AI misled you and what changed.
- Non-use: decisions needing accountability, sensitive data, relationships — naming limits signals maturity.
- Tie to role: how your usage informs product intuition (latency, failure modes, cost) rather than productivity theatre.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “How do you use AI day to day?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — specific, honest, workflow-level AI use — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

specific, honest, workflow-level AI use

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to specific, honest, workflow-level AI use; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Judgement: verification habits (source-checking, evals on your own outputs), where AI misled you and what changed. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Non-use: decisions needing accountability, sensitive data, relationships — naming limits signals maturity. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove specific, honest, workflow-level AI use, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Listing tools instead of workflows and outcomes.
- Claiming 10× productivity with no evidence.
- No mention of verification or failure — reads as hype.

## Spoken Closing

“To close: the core of this is specific, honest, workflow-level AI use. I would start by concrete workflows with artefacts: research synthesis, PRD drafting, data exploration, prototype building, meeting prep — show prompts/outputs you can describe. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
