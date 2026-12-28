---
title: Cost per request optimisation
group: AI Engineering
order: 64
---
# Cost per request optimisation

> Category: Inference / cost · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Inference cost per request doubled after a launch. Find and fix the top cost drivers without hurting quality.

## Solution

### Points

- Decompose: input tokens, output tokens, retries, model mix, cache hit rate, idle GPU capacity.
- Quick wins: prompt/context trimming, prefix caching, output length caps, small-model routing, batching utilisation.
- Quality guard: every optimisation gated on golden-set eval; report cost per successful task, not per call.
- Capacity: autoscaling to demand curve, reserved vs spot mix, quantisation where eval allows.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is measure cost per successful outcome, then cut.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Cost/request doubled -> decompose first:
  input tokens | output tokens | retries |
  model mix | cache hit rate | idle GPU capacity
        |
        v
Fixes: trim prompt/context, prefix caching,
  output caps, small-model routing, batching
        |
        v
Each gated on golden-set eval (quality held)
        |
        v
Report cost per successful task, not per call
Capacity: autoscale, reserved/spot mix, quantisation
```

## Deep dive — derivations, edge cases and decision rules

Cost per request decomposes multiplicatively, and the decomposition is the diagnostic: for API serving,

$$\text{cost/req} = (p_{\text{in}} T_{\text{in}} + p_{\text{out}} T_{\text{out}}) \times (1 + \text{retry rate}) \times \text{model-mix factor}$$; for self-hosted, $\text{cost/req} = \frac{\text{GPU-hour price}}{\text{requests/hour at SLO}}$, where requests/hour collapses with low batch occupancy, long contexts (KV pressure limits concurrency), and idle capacity held for peaks. A doubling after launch therefore has a short suspect list, each measurable from logs: input tokens grew (new system prompt, more RAG chunks, chat history accumulation — history grows quadratically over a conversation if resent in full, $\sum_t t \cdot \bar{m}$ for mean message length $\bar{m}$), output tokens grew (verbosity, missing stop sequences, reasoning tokens), retries/regenerations rose (valid-rate drop, timeouts), traffic mix shifted to a pricier model or longer-context endpoint, cache hit rate fell (prompt restructuring broke prefix sharing), or utilisation fell (autoscaling floor too high for new demand shape). Instrument cost per successful task, not per call: a cheaper call that fails and retries, or that users regenerate, is not cheaper; define success (task completion, accepted answer, valid output) and divide total spend by successes. Optimisations rank by measured share: prefix caching discounts repeated input (system prompt, tools schema, shared documents) often 50–90% on the cached portion for APIs, or saves prefill compute self-hosted; routing easy requests to a small model exploits the fact that difficulty is skewed; output caps and stop sequences cut the most expensive tokens (output typically priced 3–5× input); context trimming/compression attacks quadratic history growth; quantisation and batching raise self-hosted throughput per GPU. Each lever needs a quality gate, because the cheapest system that users abandon is infinitely expensive per success.

**Hypothetical worked example.** Baseline: 500k requests/day, mean input 2,000 tokens, output 400, prices hypothetical USD 3/M input and USD 15/M output: cost/req $= 0.006 + 0.006 = $ USD 0.012, USD 6,000/day. Post-launch it doubles to USD 0.024. Decomposition from logs: input rose to 3,400 tokens (RAG chunks 4→8 plus longer system prompt) adding $1{,}400 \times 3/\text{M} = $ USD 0.0042; output rose to 650 tokens adding $250 \times 15/\text{M} = $ USD 0.00375; retry rate 12% multiplies the subtotal; model mix shift adds the rest. Fixes sized: prefix-cache the 1,200-token system+tools prefix at 75% discount saves $1{,}200 \times 3/\text{M} \times 0.75 = $ USD 0.0027/req (USD 1,350/day); cutting RAG chunks 8→5 with reranking keeps recall (verify on eval) saving $900 \times 3/\text{M} = $ USD 0.0027/req; output cap plus conciseness instruction 650→450 saves USD 0.003/req; routing 60% of requests (classification-like) to a model at one-fifth price saves ~48% on those. Combined, cost/req falls below the original baseline without touching the core model. Sensitivity: if output tokens dominate (reasoning model emitting 4,000 thinking tokens), input-side fixes are rounding errors and the levers become reasoning-effort settings, early stopping, and routing by difficulty; always compute shares before prescribing. Crossover for self-hosting vs API: self-host wins when sustained utilisation keeps cost/token below API price — roughly when daily volume $\times$ API cost/req exceeds GPU fleet cost at $\geq$50–60% average utilisation; below that, idle capacity eats the margin.

**Edge cases and probes.** Averages hide mix shift (Simpson's paradox): cost/req can double because enterprise long-document users arrived, not because anything regressed — segment by endpoint, tenant, and task type before "fixing". Cache invalidation: a daily-changing date or user id early in the prompt destroys prefix-cache hits for everything after it; order prompts static-first, dynamic-last. Retry storms: a downstream timeout causing client retries triples spend while looking like demand growth; idempotency and backoff are cost controls. Reasoning/thinking tokens are billed output; cap and route them deliberately. Batch/offline APIs at ~50% discount suit non-interactive workloads (summaries, enrichment) — moving eligible traffic is often the single biggest lever. Quality guardrails: every optimisation ships behind golden-set eval plus online success-rate monitoring, with automatic rollback if cost per success rises even as cost per call falls. Reserved vs spot capacity and autoscaling to the diurnal curve address the idle-capacity term for self-hosted fleets.

**Decision rules.** Decompose before optimising: report token, retry, mix, cache, and utilisation shares weekly; attack the largest share first. Gate every cost change on eval quality and cost-per-successful-task, with rollback if success rate drops beyond a pre-set delta. Keep prompts static-first for prefix caching; alert if cache hit rate falls 10 points. Route by measured difficulty: small model default, escalate on low confidence or complexity signals, and re-measure the routing split monthly. Revisit build-vs-buy when sustained utilisation crosses ~55% or API spend exceeds fleet cost for two consecutive months.

### Sources

- Lin et al., AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration: https://arxiv.org/abs/2306.00978
- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention: https://arxiv.org/abs/2309.06180

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

measure cost per successful outcome, then cut

## Follow Up Chain

- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Quality guard: every optimisation gated on golden-set eval; report cost per successful task, not per call. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around measure cost per successful outcome, then cut: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Decompose: input tokens, output tokens, retries, model mix, cache hit rate, idle GPU capacity. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to measure cost per successful outcome, then cut; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on measure cost per successful outcome, then cut.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Cost per request optimisation”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is measure cost per successful outcome, then cut. I would start by decompose: input tokens, output tokens, retries, model mix, cache hit rate, idle GPU capacity. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
