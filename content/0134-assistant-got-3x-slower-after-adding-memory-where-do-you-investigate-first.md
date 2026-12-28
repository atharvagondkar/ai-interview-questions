---
title: Assistant got 3x slower after adding memory: where do you investigate first?
group: AI Engineering
order: 134
---
# Assistant got 3x slower after adding memory: where do you investigate first?

> Category: Agents / memory and latency · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

After adding conversational memory to your assistant, p95 latency tripled while answer quality barely moved. Walk through how you would find where the time goes and redesign memory so the product is fast again without losing useful continuity.

## Angle

From the author's production-debugging question set; curated kit scenario, company claims unverified. Tests latency attribution across the memory path.

## Model solution — key points

- Instrument before theorising: split p95 latency into memory retrieval, prompt assembly/prefill, time-to-first-token, generation, tool calls and any summarisation step, comparing traces before and after the memory launch on similar traffic.
- Suspect prompt growth first: naively appending full history or many retrieved memories inflates input tokens, so prefill and cost grow every turn; check tokens per request by turn number, not just averages.
- Check the memory read path: an unindexed vector search, a synchronous summarisation LLM call on the critical path, or serial memory-plus-RAG lookups can each add seconds that look like 'the model got slow'.
- Check write-path interference: extracting and storing memories synchronously after each reply, or locking per user, can block the next turn; memory writes usually belong off the response path.
- Redesign what memory is: keep a compact rolling summary plus a small set of retrieved, relevant facts with strict token budgets, instead of raw transcript; expire or down-rank stale memories and dedupe near-identical ones.
- Parallelise and cache: run memory retrieval concurrently with other retrieval, cache stable user-profile facts in the prompt prefix, and stream the answer so perceived latency drops even if total time is unchanged.
- Route by need: many turns need no long-term memory at all; a cheap classifier or rule can skip memory retrieval for self-contained queries, reserving the full path for references to past context.
- Verify with a budget: set explicit token and latency budgets per stage, alert on tokens-per-turn growth, and A/B quality with memory on/off per query type so you keep only the continuity that measurably helps.

## Worked example

Traces show time-to-first-token rose from 0.8s to 2.6s while generation speed is unchanged; input tokens per request grew from 2K to 11K by turn ten because full history plus 20 memories are appended, and a synchronous summariser adds another call. Capping memory to a 500-token summary plus top-3 retrieved facts, moving writes async and parallelising retrieval restores p95 close to baseline with no measured quality loss.

## Alternates — when each wins

- **Summary-only memory** — Use for single-session continuity where a rolling summary suffices and cross-session facts are unnecessary.
- **Profile-facts memory** — Use when only stable preferences/attributes matter: small structured profile, no transcript retrieval.

## Common traps

- Blaming the model/provider without stage-level latency traces.
- Appending unbounded history and calling it memory.
- Synchronous summarisation and memory writes on the response path.
- Keeping every memory forever with no relevance, expiry or dedupe.
- Optimising average latency while p95 by turn number keeps growing.

## Follow-ups

- **The same question gives different answers across sessions. How do you root-cause it systematically?** — Control variables: temperature/seed, retrieved context, memory contents, model version; replay with fixed context to separate sampling variance from context variance.
- **Your prompt works in testing but fails in production. First three checks?** — Input distribution differences, context actually assembled in prod (truncation, memory, retrieval), and model/version/parameter drift between environments.
- **Costs doubled after the memory launch. How do you cut without quality loss?** — Token budgets per stage, summary instead of transcript, skip-memory routing, prefix caching, and measuring quality per query type before/after each cut.
- **What breaks first going from 1K to 1M users?** — Stateful memory storage/retrieval hot spots, rate limits, per-user locking, and cost; design stateless serving with externalised, partitioned memory early.
- **How do you stop memory storing things it should not?** — Write policies: user consent, PII/sensitive-category filters, retention limits, user-visible memory controls and deletion that actually removes derived summaries.
- **When is long-term memory not worth it?** — Single-task or anonymous usage, strict latency/cost budgets, or regulated contexts where retention risk outweighs continuity gains.

## Closing (60–90 seconds)

Memory should be a budgeted retrieval problem, not an ever-growing transcript: measure stage latency, cap tokens, move writes off the critical path, and keep only continuity that earns its cost.

## Source

Paraphrased from: Naresh Edagotti — LinkedIn — [source post](https://www.linkedin.com/posts/naresh-edagotti-6a71a1233_you-dont-fail-ai-interviews-because-you-activity-7489624797958529024-ku56)
