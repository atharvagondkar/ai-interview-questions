---
title: How do evals actually work?
group: AI Product Manager
order: 11
---
# How do evals actually work?

> Category: Evals · Difficulty: hard · Company: Intuit / Amazon / Visa / Snap / LinkedIn / Google (reported across) · Status: multi-source reported · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Explain how you would evaluate an AI feature end to end: offline evals, human review, online metrics, and how evals gate launches.

## Solution

### Points

- Golden set: stratified real cases incl. edge, adversarial and high-stakes slices; labelled rubric; refreshed from production failures.
- Layers: deterministic checks (format, policy), model-graded with human calibration, human review for high-stakes/low-confidence.
- Online: task success, correction/regeneration rate, escalation rate, latency, cost per success; A/B with quality guardrails.
- Launch gate: per-slice bars (no slice below threshold), regression suite in CI, rollback trigger pre-committed; eval owner named.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “How do evals actually work?”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — evals as a product system, not a test set — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Production failures ----+
                        v
[Golden set: edge + adversarial + high-stakes slices]
        |
        v
Deterministic checks -> model-graded (human-calibrated)
                     -> human review (high stakes / low conf.)
        |
        v
[Per-slice ship bars + regression suite in CI]
        |
        v
Online A/B: success, corrections, escalation, latency,
            cost per success  ->  pre-committed rollback
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

evals as a product system, not a test set

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around evals as a product system, not a test set: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Golden set: stratified real cases incl. edge, adversarial and high-stakes slices; labelled rubric; refreshed from production failures. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to evals as a product system, not a test set; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Layers: deterministic checks (format, policy), model-graded with human calibration, human review for high-stakes/low-confidence. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Online: task success, correction/regeneration rate, escalation rate, latency, cost per success; A/B with quality guardrails. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove evals as a product system, not a test set, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “How do evals actually work?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is evals as a product system, not a test set. I would start by golden set: stratified real cases incl. edge, adversarial and high-stakes slices; labelled rubric; refreshed from production failures. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
