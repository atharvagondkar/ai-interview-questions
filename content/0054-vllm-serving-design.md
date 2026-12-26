---
title: vLLM serving design
group: AI Engineering
order: 54
---
# vLLM serving design

> Category: Inference / vLLM · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design LLM serving with vLLM: PagedAttention, continuous batching, prefix caching, capacity planning.

## Solution

### Points

- PagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts).
- Capacity: weights + KV per token × context × concurrency; compute max concurrent sequences from HBM budget.
- Tuning: max_num_seqs, chunked prefill, speculative decoding, quantisation (AWQ/FP8) with quality eval per option.
- Ops: autoscaling on queue depth + TTFT, model rollout canary, GPU failure draining.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is KV-cache memory is the concurrency limit.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical: 8B bf16 weights 16GB on 80GB GPU → ~60GB for KV. At ~128KB/token (GQA) → ~470k tokens ≈ 57 concurrent 8k-context requests. Concurrency is a memory equation, not a hope.

## Diagram

```text
Requests -> [vLLM scheduler: continuous batching]
        |
        v
[Prefill -> decode; chunked prefill]
        |
        v
[PagedAttention: KV cache in blocks, near-zero
 fragmentation; prefix sharing for system prompts]
        |
Capacity: weights + KV/token x context x concurrency
  -> max concurrent sequences from HBM budget
Tuning: max_num_seqs, speculative decoding,
  AWQ/FP8 quantisation (quality eval each)
Ops: autoscale on queue + TTFT; canary; drain failures
```

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

KV-cache memory is the concurrency limit

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: PagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts). Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to KV-cache memory is the concurrency limit; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Capacity: weights + KV per token × context × concurrency; compute max concurrent sequences from HBM budget. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Tuning: max_num_seqs, chunked prefill, speculative decoding, quantisation (AWQ/FP8) with quality eval per option. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on KV-cache memory is the concurrency limit.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “vLLM serving design”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is KV-cache memory is the concurrency limit. I would start by pagedAttention: KV cache in blocks, near-zero fragmentation, sharing for common prefixes (system prompts). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
