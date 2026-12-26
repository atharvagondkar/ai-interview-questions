---
title: Voice agent product metrics
group: AI Product Manager
order: 26
---
# Voice agent product metrics

> Category: Voice / metrics · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You own a voice AI agent for customer calls. Define success metrics, quality bar and the human-handoff design.

## Solution

### Points

- Primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days.
- Latency budget: response gap users tolerate (~<800ms feels natural); barge-in, interruption handling, accent/language coverage slices.
- Handoff: warm transfer with transcript+summary, never make user repeat; handoff rate by intent is a quality signal, not failure.
- Evals: call recordings sampled + graded weekly; synthetic callers for regression; disclosure that it is AI where required.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Voice agent product metrics”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — voice = latency + trust + resolution, in that order — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Caller -> [Voice agent] -> resolution without human?
              |                    |
              |                    v
              |             CSAT, cost/resolved call
              v
   Latency: response gap ~<800ms, barge-in handled
   Slices: accent / language / intent
              |
              v
   Warm handoff: transcript + summary, no repeating
Guardrails: complaints, repeat calls within 7 days
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

voice = latency + trust + resolution, in that order

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to voice = latency + trust + resolution, in that order; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Latency budget: response gap users tolerate (~<800ms feels natural); barge-in, interruption handling, accent/language coverage slices. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Handoff: warm transfer with transcript+summary, never make user repeat; handoff rate by intent is a quality signal, not failure. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove voice = latency + trust + resolution, in that order, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Voice agent product metrics”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is voice = latency + trust + resolution, in that order. I would start by primary: resolution rate without human, CSAT, cost per resolved call; guardrails: complaint rate, repeat-call rate within 7 days. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
