---
title: Eval harness in CI
group: AI Engineering
order: 57
---
# Eval harness in CI

> Category: Evals / LLMOps · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Build an eval harness that gates prompt/model changes in CI without slowing every PR to a crawl.

## Solution

### Points

- Tiered: deterministic checks + small golden set per PR (minutes), full suite nightly/on release.
- Graders: exact/schema checks first, model judge calibrated against human labels, human review for regressions.
- Flakiness: repeat runs, confidence intervals, threshold on slice deltas not single scores.
- Reporting: diff view per case (before/after), cost/latency deltas, owner sign-off for intentional regressions.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is fast smoke evals + deep nightly evals.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
PR: prompt/model change
        |
        v
Tier 1 (minutes): deterministic checks + small golden set
        |
        v
Graders: schema/exact first, calibrated model judge,
  human review for regressions
        |
        v
Slice deltas with repeats + confidence intervals
  (not single scores); per-case before/after diff
        |
        v
Full suite nightly / on release; owner sign-off
for intentional regressions; cost/latency deltas shown
```

## Deep dive — derivations, edge cases and decision rules

An eval gate is a statistical test, and most CI eval pain comes from running it underpowered. For a binary pass/fail metric with true rate $p$ over $n$ cases, the standard error is

$$\sqrt{p(1-p)/n}$$

at $p = 0.8$ and $n = 100$, that is 4 percentage points, so a measured drop from 82% to 78% is well within noise and gating on it trains engineers to ignore the gate. Detecting a real 3-point regression (80% to 77%) at 80% power needs roughly $n \approx 16\,p(1-p)/\delta^2 = 16 \times 0.16 / 0.0009 \approx 2{,}800$ cases per arm unpaired — far too many for per-PR runs at frontier-model prices. Three escapes. First, pair the comparison: run old and new on the *same* cases and test on discordant pairs only (McNemar-style), which removes case-difficulty variance and can cut required $n$ several-fold when versions mostly agree. Second, tier the suite: a small, fast, deterministic smoke set per PR (schema checks, exact-match, safety refusals — near-zero variance, catches catastrophic breakage in minutes) and the full statistical suite nightly or pre-release where thousands of cases are affordable. Third, gate on slices with pre-registered thresholds and report confidence intervals, not point scores: a 5-point drop on a 40-case safety slice is a signal to investigate, while a 1-point wobble on the 2,000-case average is not. Judge-based grading adds its own variance and bias: calibrate the judge against human labels (report agreement, e.g. Cohen's $\kappa$, and slice-wise bias such as length preference), pin judge model and prompt versions, and re-calibrate on any change — an unpinned judge makes last month's scores incomparable. Flakiness from sampling temperature: run evals at temperature 0 where the product allows, or repeat $k$ times and average, noting variance falls as $1/k$ while cost rises as $k$.

**Hypothetical worked example.** Per-PR budget: 10 minutes and a hypothetical USD 2 of model spend. A 200-case golden set at USD 0.01/case costs USD 2 and, paired against baseline on identical cases, can detect regressions of roughly 5+ points reliably — enough to catch a broken prompt, not a subtle 2-point quality slide. Nightly: 3,000 cases at USD 30 detects ~2-point moves unpaired, ~1-point paired. The sensitivity question is what regression size you must catch before release: if a 2-point drop on a core slice costs more than USD 30/night in churn or support load, nightly full runs are cheap insurance; if the product is pre-launch with 100 users, the same spend is waste and weekly runs suffice. Crossover on judge vs human grading: human labels at, say, USD 1/case make 3,000 cases USD 3,000 — impossible nightly — so humans label a rotating 200-case calibration subset monthly, the judge grades the rest, and judge-human agreement below $\kappa \approx 0.6$ triggers judge prompt/model revision before scores are trusted again.

**Edge cases and probes.** Golden-set contamination: cases that developers iterate against stop measuring generalisation, so hold out a rotating fresh slice from production traffic (privacy-reviewed) and never tune prompts on it. Distribution shift: a suite frozen at launch silently stops representing users; refresh slices quarterly from real failures. "The eval failed but the change is obviously better" — provide a diff view of flipped cases and an owner sign-off path for intentional regressions (e.g. stricter refusals), recorded with the PR, rather than forcing engineers to game the metric. Cost/latency regressions belong in the same gate: a prompt that gains 1 point at 3× tokens is a product decision, surfaced explicitly. Non-determinism in tools/retrieval during evals: freeze fixtures or record-and-replay tool responses, else you are measuring the weather. Multiple comparisons: gating on 30 slices at 5% significance yields false alarms by construction — use stricter per-slice thresholds or require confirmation on the nightly run before blocking release.

**Decision rules.** Per PR: deterministic checks plus ~200 paired cases, hard-fail only on catastrophic or safety-slice regressions, warn otherwise. Nightly/pre-release: full suite sized from the power calculation for the smallest regression you care about, with paired comparisons and confidence intervals in the report. Block release if a pre-registered core slice drops beyond its threshold with the interval excluding zero; require named-owner sign-off for any intentional regression. Re-calibrate the judge monthly and on any judge change; if $\kappa < 0.6$ against fresh human labels, freeze gating on judge scores until fixed. Track eval spend as a line item; if nightly cost exceeds ~1% of inference spend, shrink via pairing and slice sampling rather than cutting coverage blindly.

### Sources

- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena: https://arxiv.org/abs/2306.05685
- Liang et al., Holistic Evaluation of Language Models (HELM): https://arxiv.org/abs/2211.09110

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

fast smoke evals + deep nightly evals

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Flakiness: repeat runs, confidence intervals, threshold on slice deltas not single scores. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around fast smoke evals + deep nightly evals: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Tiered: deterministic checks + small golden set per PR (minutes), full suite nightly/on release. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to fast smoke evals + deep nightly evals; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on fast smoke evals + deep nightly evals.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Eval harness in CI”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is fast smoke evals + deep nightly evals. I would start by tiered: deterministic checks + small golden set per PR (minutes), full suite nightly/on release. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
