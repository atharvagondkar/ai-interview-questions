---
title: Batching 100 inputs on one GPU
group: AI Engineering
order: 53
---
# Batching 100 inputs on one GPU

> Category: Inference · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Serve 100 inputs efficiently on a single GPU: batching strategy, padding waste, latency/throughput trade-off.

## Solution

### Points

- Static batching wastes compute on padding and waits for longest sequence; sort by length to reduce waste.
- Continuous (iteration-level) batching: requests join/leave each decode step — the vLLM/TGI answer.
- Prefill vs decode scheduling: chunked prefill so long prompts don't stall ongoing decodes (TTFT vs TPOT).
- Measure: tokens/sec, p95 latency, GPU utilisation, cost per 1k tokens at target latency SLO.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is continuous batching and sequence packing.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
100 inputs, varied lengths, one GPU
        |
        v
Sort by length (less padding waste)
        |
        v
[Continuous batching: join/leave each decode step]
   chunked prefill: long prompts do not stall decodes
        |
        v
Measure: tokens/sec, p95 latency, GPU utilisation,
  cost per 1k tokens at latency SLO (TTFT vs TPOT)
Static batching waits for the longest sequence
```

## Deep dive — derivations, edge cases and decision rules

The physics: decode is memory-bandwidth-bound, prefill is compute-bound, and batching exploits the asymmetry. Generating one token for a batch of $B$ sequences requires reading all model weights once — for a 7B model in FP16, ~14 GB — regardless of $B$, plus reading each sequence's KV cache. On a GPU with ~2 TB/s HBM bandwidth (A100-class), the weight read alone floors step time at $14\ \text{GB} / 2\ \text{TB/s} = 7$ ms, whether $B = 1$ or $B = 100$. Throughput therefore scales almost linearly with batch size until compute or KV-cache bandwidth binds:

$$\text{tokens/s} \approx B / t_{\text{step}}$$ Arithmetic intensity makes this precise: decode does ~$2N$ FLOPs per token for $N$ parameters while moving $2N$ bytes of weights, an intensity near 1 FLOP/byte at $B=1$, far below the ~100+ FLOP/byte ridge point of modern GPUs; batching multiplies FLOPs per weight-byte by $B$, so you need $B$ in the dozens before decode becomes compute-bound. Prefill is the opposite: processing a prompt of $P$ tokens is a large matrix multiply with intensity ~$P$ FLOPs/byte, compute-bound and efficient even alone — which is why a long prefill injected into a decode batch stalls every decoding sequence (head-of-line blocking), and chunked prefill caps the prefill tokens per step to bound that stall. Padding waste in static batching: if sequences in a batch have lengths $\ell_i$ padded to $\ell_{\max}$, wasted compute fraction is $1 - \sum \ell_i / (B \ell_{\max})$; sorting by length before batching shrinks the spread within each batch, and continuous batching removes the problem structurally by retiring finished sequences and admitting new ones at each iteration instead of waiting for the longest.

**Hypothetical worked example.** 100 inputs, prompts ~500 tokens, outputs averaging 200 tokens with a spread of 50–600. Static batch of all 100: the batch runs until the 600-token sequence finishes, so decode steps = 600 while mean useful steps = 200; roughly two-thirds of sequence-slots in later steps are padding or finished-but-held, and every user waits for the slowest. Continuous batching with max 32 concurrent sequences: each step retires finishers and admits from the queue, total decode steps across the workload $\approx 100 \times 200 / 32 = 625$ step-equivalents at full occupancy, but mean latency per request drops because short requests exit early instead of waiting 600 steps. Throughput sensitivity: at $B=8$, step time maybe 8 ms (weight-bound) giving $8/0.008 = 1{,}000$ tokens/s; at $B=64$, KV reads and compute push step time to, say, 20 ms, giving $64/0.02 = 3{,}200$ tokens/s — 3.2× throughput for 2.5× per-token latency. The crossover is set by your latency SLO: if p95 time-per-output-token must stay under 50 ms, you can push $B$ until step time approaches that bound; beyond it, extra batching buys throughput with SLO violations. KV cache capacity also caps $B$: at ~0.5 MB/token for a 7B model (32 layers, GQA-dependent), 32 sequences × 700 tokens × 0.5 MB $\approx$ 11 GB, which must fit alongside 14 GB weights.

**Edge cases and probes.** "Just batch all 100" fails on memory (KV for 100 long sequences), on latency (head-of-line), and on fairness (one 8k prompt delays 99 short ones) — chunked prefill plus a token budget per step, not a sequence count, is the real control knob. Sorting by length helps offline throughput jobs but hurts online latency if short requests wait to form a sorted batch; use a short batching window (e.g. 5–20 ms) only when arrival rate is high enough to fill batches within it. Quantisation (FP8/INT8 weights) halves weight bytes, roughly halving the bandwidth floor on step time, but KV cache dtype matters as much at large $B$. Measure goodput — tokens/s delivered within SLO — not raw tokens/s, or the optimiser will happily violate latency to inflate throughput.

**Decision rules.** Default to continuous batching with a per-step token budget; set max concurrent sequences from the KV-memory equation, not by trial. Cap prefill chunk size so worst-case decode stall stays under ~2× normal step time (chunk of 512–2,048 tokens is a typical starting range). Increase batch size while marginal throughput gain per added sequence exceeds ~5% and p95 TPOT stays within SLO; stop at whichever binds first. For offline bulk jobs with no latency SLO, sort by length and maximise batch; for online traffic, never hold a request more than ~20 ms to form a batch. Re-derive the numbers whenever model, dtype, or GPU changes — the bandwidth floor moves with all three.

### Sources

- Yu et al., Orca: A Distributed Serving System for Transformer-Based Generative Models: https://arxiv.org/abs/2206.02328
- Agrawal et al., Sarathi: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills: https://arxiv.org/abs/2308.16369

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

continuous batching and sequence packing

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around continuous batching and sequence packing: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Static batching wastes compute on padding and waits for longest sequence; sort by length to reduce waste. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to continuous batching and sequence packing; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Continuous (iteration-level) batching: requests join/leave each decode step — the vLLM/TGI answer. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Prefill vs decode scheduling: chunked prefill so long prompts don't stall ongoing decodes (TTFT vs TPOT). Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on continuous batching and sequence packing.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Batching 100 inputs on one GPU”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is continuous batching and sequence packing. I would start by static batching wastes compute on padding and waits for longest sequence; sort by length to reduce waste. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
