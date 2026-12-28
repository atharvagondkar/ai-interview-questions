---
title: First token takes 3.5 seconds: fix AI latency as a PM
group: AI Product Manager
order: 151
---
# First token takes 3.5 seconds: fix AI latency as a PM

> Category: Inference / latency · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your AI feature's time-to-first-token exceeds 3.5 seconds and users are abandoning. As PM, how do you diagnose and fix latency without destroying quality or margins?

## Angle

Latency is a funnel: measure queueing, retrieval, prefill and decode separately, then buy speed where users feel it.

## Model solution — key points

- Instrument the path: client → gateway queue → retrieval/tools → prompt prefill → first token → full completion; report p50/p95 per stage, not averages.
- Stream tokens and show progress immediately; perceived latency drops even before true latency does — but do not use streaming to hide a broken backend.
- Shrink prefill: prune retrieved context, compress history, cache stable prefixes (system prompt, tools, documents) and reuse across turns.
- Route by difficulty: small/fast model or cached answer for simple intents, escalate to the large model only when evals say quality needs it.
- Parallelise independent work (retrieval, tool calls, moderation) and prefetch likely context while the user types.
- Set latency budgets per use case with quality guardrails: every speed fix re-runs the eval set and cost-per-task dashboard.
- Negotiate capacity honestly: rate limits, concurrency and regional routing are product decisions with margin consequences.

## Worked example

Illustrative: if traces show 1.8s in retrieval of 20 chunks, 1.2s prefill of a bloated prompt and 0.5s queueing, then rerank-to-5 plus prefix caching beats a model downgrade that would hurt quality.

## Alternates — when each wins

- **Async mode** — For long tasks, acknowledge, run in background and notify — honesty beats a spinner.
- **Edge/small-model first** — On-device or small-model instant draft, refined by the large model when needed.

## Common traps

- Optimising total generation time while users abandon before first token.
- Downgrading the model globally without slice-level quality evals.
- Reporting mean latency while p95 users churn.
- Adding agent/tool steps with no latency budget per step.

## Follow-ups

- **Streaming vs faster model — which first?** — Streaming is usually days of work and helps perception; model routing helps true latency and cost. Sequence by trace data.
- **Quality drops after context pruning — then what?** — Prune by relevance with reranking/compression and measure faithfulness per slice; restore context where harm concentrates.
- **How does latency affect pricing/margin?** — Faster often means smaller models or caching — model cost per successful task, not per token.
- **p95 spikes at peak hours?** — Capacity, queueing and autoscaling; consider graceful degradation (shorter answers, async mode) over timeouts.
- **Voice interface latency budget?** — Far tighter (sub-second feel); pipeline ASR/LLM/TTS streaming and filler acknowledgements.
- **When is slow acceptable?** — Deep research/batch tasks with progress UI and notifications — set expectations explicitly.

## Closing (60–90 seconds)

I would trace where the 3.5 seconds lives, stream immediately, cut context and cache prefixes, route simple work to fast models — and prove on evals that speed did not buy abandonment at the price of trust.

## Source

Paraphrased from: ishandhiman03 (slug only; LinkedIn curated AI PM trap-questions post; paraphrased) — [source post](https://www.linkedin.com/posts/ishandhiman03_80-of-product-managers-fail-their-ai-technical-activity-7504894463463346176-DeXA)
