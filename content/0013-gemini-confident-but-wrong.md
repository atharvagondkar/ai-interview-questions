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

## Deep dive — derivations, edge cases and decision rules

Confident wrongness is a calibration failure with a harm multiplier: users rationally allocate verification effort according to how sure the assistant sounds, so fluent certainty suppresses exactly the checking that would catch the error. The headline metric is therefore not raw accuracy but the confident-wrong rate, $P(\text{wrong} \mid \text{high expressed confidence})$, tracked by topic and stakes. Calibration can be summarised by comparing stated or implied confidence $q$ with empirical accuracy in bins:

$$
ECE=\sum_b \frac{n_b}{N}\,\bigl|\text{acc}(b)-\text{conf}(b)\bigr|
$$

but ECE alone hides the tail: a system can be well calibrated on trivia and dangerously overconfident on medical, financial or legal questions. Slice by stakes and by query type — volatile facts (prices, office-holders), contested topics, personal data, multi-hop reasoning — because each has a different fix: retrieval with freshness dates, multiple perspectives, refusal/clarification, or step-by-step verification respectively.

Interventions form a stack. Grounding: retrieve and cite sources the user can open, with the claim tied to the cited span, not decorative links. Abstention: reward “I don't know” in evals so the model is not trained to always answer; tune the abstention threshold by stakes, accepting lower coverage where error cost is high. Self-consistency and verifier models catch a subset of reasoning slips, at latency and cost. UX: uncertainty must be legible at reading speed — a visible “sources disagree” or “last verified” marker beats a footnote — and correction must be one tap, feeding evals. Tone is a safety feature: hedging language should track actual uncertainty, which means training and prompting against uniform fluency.

**Hypothetical sensitivity example.** Hypothetically, 10 million answers monthly, 88% accurate overall. In the high-confidence slice, 6 million answers, accuracy is 91%, so confident-wrong answers number $6{,}000{,}000\times0.09=540{,}000$. Suppose citations plus an abstention threshold move 4% of high-confidence answers (240,000) to hedged/abstained, and those were disproportionately error-prone at 35% wrong: errors removed $\approx84{,}000$, cutting confident-wrong to about 456,000, a 16% harm reduction for a 4% coverage cost in that slice. If instead you chase overall accuracy from 88% to 89% on easy queries, confident-wrong barely moves. Break-even framing for a medical slice: if a wrong answer's expected harm is 100x the value of a correct one, you should answer only when $P(\text{correct}) > 100/101 \approx 99\%$ in that slice, otherwise abstain and route to a professional — a threshold that looks like “low coverage” and is in fact correct product judgement. Sensitivity: halving harm weight to 50x still demands about 98%.

Probes: “Users hate hedging and churn to a confident competitor.” Test it: measured trust and retention after a visible error usually punish false confidence more than calibrated caution, and segment by stakes rather than assuming one preference. “Citations can be fabricated too.” Verify citation entailment automatically and sample-audit; a citation that does not support the claim counts as a confident-wrong answer. “The model is right but the user believes a falsehood.” Show sources, acknowledge the dispute, and do not mirror the user's error for rapport — sycophancy is confident wrongness with good manners. “Freshness?” Date-stamp volatile answers and retrieve at answer time; a correct answer from last year is a wrong answer today.

Decision rules: if confident-wrong rate in a high-stakes slice exceeds its pre-set ceiling, then raise abstention there even at coverage cost. If expressed confidence and accuracy diverge by more than about 10 points in any major slice, then tone/hedging is recalibrated before new capability launches. If citations fail entailment checks above a small threshold, then citations are suppressed rather than shown decoratively. If user corrections cluster on a topic, then that topic enters the golden set within the week and answers are hedged until it passes.

### Sources

- On calibration of modern neural networks: https://arxiv.org/abs/1706.04599
- TruthfulQA, measuring truthfulness in generation: https://arxiv.org/abs/2109.07958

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
