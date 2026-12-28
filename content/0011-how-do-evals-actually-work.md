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

## Deep dive — derivations, edge cases and decision rules

An eval system is a measurement instrument, and the first question is whether it can detect the change you care about. A golden set of $n$ cases estimating a pass rate near $p$ has standard error roughly $\sqrt{p(1-p)/n}$; at $p=0.85$ and $n=200$, that is about 2.5 points, so a “2-point improvement” is inside noise. Paired comparison on the same cases is far more powerful than two independent samples, because case difficulty cancels: what matters is the discordant pairs where versions disagree. This statistical reality should shape the whole design — stratified slices with enough cases per slice to see regressions where harm concentrates, paired scoring for model/prompt changes, and confidence intervals reported beside every headline number.

$$
SE(\hat p)\approx\sqrt{\frac{\hat p(1-\hat p)}{n}},\qquad
\text{ship only if lower bound} > \text{bar, per slice}
$$

Layers exist because graders fail differently. Deterministic checks catch format, policy and tool-call validity cheaply and exactly. Model judges scale semantic grading but carry biases — verbosity, position, self-preference — so they are calibrated against human labels on a rotating sample, with agreement tracked like a production metric. Human review is reserved for high-stakes, low-confidence and judge-disagreement cases, where its cost buys the most information. Production closes the loop: corrections, regenerations, escalations and thumbs-down become candidate golden cases after deduplication and privacy review, so the set ages toward real failure modes instead of freezing at launch-day imagination.

**Hypothetical sensitivity example.** Hypothetically, a support copilot golden set has 600 cases: 400 routine, 120 difficult, 80 adversarial/policy. Version B beats A overall, 87% versus 85%, a 2-point gain. But on the adversarial slice B falls from 78% to 69% (about 62/80 to 55/80), while routine cases gain. If adversarial failures carry regulatory cost, the average is the wrong decision statistic; per-slice bars block the launch. Power check: to detect a true 3-point paired improvement with discordance around 12% of cases, you need on the order of several hundred cases; with only 100, the same observed gain is anecdote. Cost sensitivity: human grading 600 cases at ₹180 each is ₹1.08 lakh per full run — too slow for every prompt tweak — while a calibrated judge at ₹6 per case is ₹3,600, with human audit on 10%. Break-even for judge adoption is not cost but agreement: if judge-human agreement falls below, say, Cohen's $\kappa=0.6$ on the audit sample, judge scores stop gating launches until recalibrated.

Probes: “The team wants one quality score for leadership.” Give the headline with slice minimums and the worst regression named; a single number that hides a policy slice is misreporting. “Users say it feels worse but evals are green.” Your golden set is missing the felt failure — mine production corrections and support tickets for new slices before arguing. “Can we eval with synthetic cases only?” Synthetic cases test coverage of imagined failures; real cases carry the distribution, so synthetic augments, never replaces. “Who owns evals?” A named owner with authority to block launch, separate from the feature team's ship incentive, or the gate will bend under deadline pressure.

Decision rules: if any high-stakes slice is below its bar, then no launch, whatever the average says. If the confidence interval for a claimed improvement includes zero on paired analysis, then collect more cases or call it a tie and decide on cost/latency. If judge-human agreement degrades, then human grading temporarily re-expands and the judge is recalibrated. If production failure modes are absent from the golden set, then adding them outranks new feature evals. If rollback triggers are not pre-committed, then the launch is not approved.

### Sources

- HELM, holistic evaluation of language models: https://arxiv.org/abs/2211.09110
- Judging LLM-as-a-judge with MT-Bench: https://arxiv.org/abs/2306.05685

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
