---
title: Gemini confident but wrong
group: AI Product Manager
order: 13
---
# Gemini confident but wrong

> Category: Trust / quality · Difficulty: hard · Company: Google · Status: single report · Sourcename: Garage Labs — reported PM/AI PM question bank (2026)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your assistant answers confidently and is wrong. How do you reduce harm: product, model and UX interventions, and how do you measure it?

## Solution

### Points

- Measure calibration: stated/implied confidence vs actual accuracy by topic; confident-wrong rate is the headline harm metric.
- Product: citations to sources, 'I don't know' behaviour rewarded in evals, disambiguation questions, freshness dates on volatile facts.
- UX: uncertainty signalling that users actually notice (not fine print), easy correction/report flow, show alternatives for contested topics.
- Model/system: retrieval grounding, self-consistency checks, abstention thresholds tuned per stakes — medical/financial stricter than trivia.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Gemini confident but wrong”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — calibrated confidence and visible uncertainty — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
User question -> [Retrieval grounding + freshness check]
                        |
                        v
              [Answer with citations]
                        |
        confidence vs accuracy by topic (calibration)
              |                       |
              v                       v
      Confident + grounded     Low confidence / contested
              |                       |
              v                       v
           Ship answer      "I don't know" / disambiguate /
                            show alternatives; stricter
                            thresholds: medical, financial
Headline harm metric: confident-wrong rate
```

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

calibrated confidence and visible uncertainty

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to calibrated confidence and visible uncertainty; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Product: citations to sources, 'I don't know' behaviour rewarded in evals, disambiguation questions, freshness dates on volatile facts. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: UX: uncertainty signalling that users actually notice (not fine print), easy correction/report flow, show alternatives for contested topics. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around calibrated confidence and visible uncertainty: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove calibrated confidence and visible uncertainty, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Gemini confident but wrong”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is calibrated confidence and visible uncertainty. I would start by measure calibration: stated/implied confidence vs actual accuracy by topic; confident-wrong rate is the headline harm metric. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
