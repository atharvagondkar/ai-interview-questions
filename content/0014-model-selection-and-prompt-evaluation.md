---
title: Model selection and prompt evaluation
group: AI Product Manager
order: 14
---
# Model selection and prompt evaluation

> Category: Evals / model selection · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You must choose between three models and two prompt versions for a support copilot. Design the evaluation and decision process.

## Solution

### Points

- Golden set from real tickets, stratified by intent/difficulty/language; blind human grading with rubric + calibrated model judge for scale.
- Scorecard: task success, faithfulness, tone/policy, p95 latency, cost per resolved ticket; weight by business value, publish weights before seeing results.
- Prompt changes are code: versioned, regression-tested, canary rollout; no prompt tweak ships on vibes.
- Decision rule pre-committed: e.g. ship cheapest model within 2 pts of best quality if latency/cost gains are material.

### Structure

- Frame before solving: name the user, the job, and why AI (not a deterministic feature) is the right tool for “Model selection and prompt evaluation”. State your assumptions out loud.
- Anchor on the outcome metric and its guardrails first — deciding on evidence: quality, latency, cost, risk — then work backwards to the product surface.
- Segment: who gets value first, who is harmed or excluded, and what the wedge cohort looks like.
- Design the AI behaviour: inputs, outputs, confidence/uncertainty UX, human-in-the-loop points, and failure fallbacks.
- Evals and launch: offline golden set, online experiment, quality bar, staged rollout, rollback trigger.
- Economics and risks: cost per successful outcome, latency, safety/abuse, and what would make you kill it.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Real support tickets (intent x difficulty x language)
        |
        v
[Golden set] -> 3 models x 2 prompt versions
        |
        v
Blind human grading + calibrated model judge
        |
        v
Scorecard: success | faithfulness | tone/policy
           p95 latency | cost per resolved ticket
        |
        v
Pre-committed rule, e.g. cheapest within 2 pts of best
Prompts versioned, regression-tested, canary rollout
```

## Deep dive — derivations, edge cases and decision rules

Choosing between three models and two prompts is a six-arm comparison pretending to be a bake-off, and the design must prevent the most common self-deception: picking the winner on the same data, weights and rubric invented after seeing results. Pre-commit the scorecard — task success, faithfulness to policy/source, tone, p95 latency, cost per resolved ticket — with weights reflecting business value, and publish them before grading. The decision quantity is expected utility per ticket,

$$
U = w_q Q - w_c C_{\text{resolved}} - w_l L_{\text{p95}} - w_r R_{\text{policy}}
$$

with $Q$ measured on a stratified golden set of real tickets (intent, difficulty, language, customer tier), graded blind. Because the same cases are run through every arm, comparisons are paired: report differences with intervals, not six independent percentages. Model judges scale grading after calibration against human labels; humans grade the audit sample and all policy-critical slices.

Prompt versions are code. They are versioned, diffed, regression-tested on the golden set plus a frozen “never break” suite, and canaried with rollback. A prompt that wins by exploiting judge verbosity, or by memorising golden phrasing, is overfitting; hold out a rotating fresh slice from recent tickets to detect it. Also test interactions: the best prompt on model A may be mediocre on model B, so evaluate the six combinations actually under consideration, not models and prompts independently.

**Hypothetical sensitivity example.** Hypothetically, 900 golden tickets. Model X: quality 86.2%, cost ₹41 per resolved ticket, p95 2.1s. Model Y: 85.4%, ₹17, p95 1.2s. Model Z: 88.0%, ₹96, p95 3.8s. Paired intervals: X versus Y difference +0.8 points, interval roughly $[-0.6, +2.2]$ — a statistical tie; Z versus X +1.8 points, interval $[+0.4, +3.2]$ — real but small. At 400,000 tickets monthly, choosing Y over X saves $400{,}000\times24=₹96$ lakh monthly for an unproven 0.8-point quality difference; choosing Z over X costs $400{,}000\times55=₹2.2$ crore for about $400{,}000\times0.018=7{,}200$ extra resolved tickets, i.e. roughly ₹3,056 per extra resolution — justified only if a resolution is worth more than that, or if Z's gain concentrates in high-value slices. Break-even value per extra success is exactly that ₹3,056; below it, route only difficult/high-value tickets to Z. Sensitivity: if Y's quality deficit is real and concentrated in billing disputes, a router (Y default, X/Z for billing) beats any single-model choice.

Probes: “Leadership wants the flagship model everywhere.” Show cost per extra resolution by slice and let them buy it knowingly for the slices where it pays. “The judge prefers longer answers.” Length-control the rubric, blind model identity, randomise order, and audit judge-human agreement. “A prompt tweak fixed the demo case.” It ships only if the full suite, including the frozen regression set, stays green. “Languages beyond English/Hindi?” Stratify and set per-language bars; an average can hide a language the copilot effectively cannot serve. “Vendor updates the model silently.” Pin versions where possible and run the golden set on a schedule against production, alerting on drift.

Decision rules: if the cheapest model is within the pre-committed margin (for example 2 points) of the best quality and materially cheaper or faster, then ship the cheapest, with routing for hard slices. If a slice breaches its policy/faithfulness floor on any arm, then that arm is eliminated regardless of average utility. If paired intervals include zero, then decide on cost, latency and risk, and say it was a tie. If judge-human agreement drops, then grading reverts to humans until recalibration. If a prompt change cannot be regression-tested, then it does not ship.

### Sources

- Length-controlled AlpacaEval: https://arxiv.org/abs/2404.04475
- LMSYS, model evaluation research: https://lmsys.org/

## Rubric

- **Problem framing & user insight** — 20 pts
- **Metric design (north star + guardrails)** — 20 pts
- **AI behaviour, uncertainty & failure UX** — 20 pts
- **Evals, experiment & launch bar** — 15 pts
- **Economics, safety & trade-offs** — 15 pts
- **Structure & communication** — 10 pts

## Angle

deciding on evidence: quality, latency, cost, risk

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Scorecard: task success, faithfulness, tone/policy, p95 latency, cost per resolved ticket; weight by business value, publish weights before seeing results. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Prompt changes are code: versioned, regression-tested, canary rollout; no prompt tweak ships on vibes. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around deciding on evidence: quality, latency, cost, risk: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Golden set from real tickets, stratified by intent/difficulty/language; blind human grading with rubric + calibrated model judge for scale. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Narrow wedge first, platform later

#### When

Wins when trust/quality is unproven: ship one high-frequency job for one segment, prove deciding on evidence: quality, latency, cost, risk, then generalise. Loses when network effects or platform lock-in are the whole game.
#### Title

Human-in-the-loop copilot instead of autonomous agent

#### When

Wins when error cost is high or accountability matters (money, health, legal): AI drafts, human approves, autonomy is earned per action type as evals clear the bar.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Model selection and prompt evaluation”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is deciding on evidence: quality, latency, cost, risk. I would start by golden set from real tickets, stratified by intent/difficulty/language; blind human grading with rubric + calibrated model judge for scale. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
