---
title: LLM as binary classifier via log-probs
group: AI Engineering
order: 40
---
# LLM as binary classifier via log-probs

> Category: Model internals · Difficulty: hard · Company: Anthropic · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Turn an LLM into a binary classifier using its log-probs and log-sum-exp. Design, calibrate, and know when not to.

## Solution

### Points

- Score = logprob(' yes') vs logprob(' no') at the answer position; softmax over the two (log-sum-exp normalisation) gives P(yes).
- Watch tokenisation: label variants ('Yes',' yes','YES') must be summed or constrained to one canonical token.
- Calibration: temperature/Platt scaling on labelled set; threshold chosen by cost of FP vs FN, not 0.5 by default.
- Limits: prompt sensitivity, no training signal, cost vs a small classifier — fine-tune/distil when volume justifies.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is normalising label-token log-probs into a calibrated score.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Input + prompt -> LLM -> log-probs at answer position
                              |
              logprob(" yes") vs logprob(" no")
                              |
                              v
        Softmax over the two (log-sum-exp) -> P(yes)
                              |
        Calibrate: temperature / Platt on labelled set
        Threshold by FP vs FN cost, not 0.5 by default
Watch: label token variants summed or one canonical token
Volume grows -> fine-tune/distil a small classifier
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

normalising label-token log-probs into a calibrated score

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Score = logprob(' yes') vs logprob(' no') at the answer position; softmax over the two (log-sum-exp normalisation) gives P(yes). Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to normalising label-token log-probs into a calibrated score; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Watch tokenisation: label variants ('Yes',' yes','YES') must be summed or constrained to one canonical token. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Calibration: temperature/Platt scaling on labelled set; threshold chosen by cost of FP vs FN, not 0.5 by default. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on normalising label-token log-probs into a calibrated score.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “LLM as binary classifier via log-probs”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is normalising label-token log-probs into a calibrated score. I would start by score = logprob(' yes') vs logprob(' no') at the answer position; softmax over the two (log-sum-exp normalisation) gives P(yes). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
