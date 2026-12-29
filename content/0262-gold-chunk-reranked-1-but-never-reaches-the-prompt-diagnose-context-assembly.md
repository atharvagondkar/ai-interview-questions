---
title: 'Gold chunk reranked #1 but never reaches the prompt: diagnose context assembly'
group: AI Engineering
order: 262
---
# Gold chunk reranked #1 but never reaches the prompt: diagnose context assembly

> Category: RAG debugging / context assembly · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

Your RAG system retrieves the gold chunk and your cross-encoder reranks it #1, yet the final answer is wrong and the citation is missing. Retrieval evals (recall@k, MRR, nDCG) are all green. Walk through how you prove where the chunk was lost, what instrumentation you add so this class of failure is visible forever, and how you choose the packing policy when a chunk does not fit the remaining token budget: skip the oversized chunk and keep packing lower ranks, or stop packing entirely? Cover token counting, ordering, and the test suite you would put in CI.

## Angle

the failure lives after the last retrieval metric, in the untested assembly loop

## Model solution — key points

- Reframe first: recall@k/MRR/nDCG are measured at reranker output, before assembly. A chunk dropped while packing the prompt still counts as retrieved, so green retrieval metrics cannot exonerate the pipeline. Define post-assembly in-prompt recall: fraction of gold chunks present in the exact rendered prompt sent to the model. The gap between recall@k and in-prompt recall is the assembly loss, and it is the number this incident is about.
- Prove it on one request before theorising: replay the failing query and dump every stage — retrieved IDs, reranked order with scores, the assembler's include/drop decision per chunk with reason, and the final rendered prompt (the wire payload, not the assembler's return value). Diff reranked list vs prompt contents. Common culprits: budget exhausted by system/tools/history before evidence; an oversized rank-1 chunk skipped or stopping the pack; reorder-for-attention applied before budget trim so rank 1 lands last and gets cut; dedupe or score-floor filters; provider-side truncation of an over-long prompt.
- Count tokens the way the model does: with the called model's tokenizer, on the fully rendered prompt including separators, citation tags, chunk headers/metadata, role wrappers and tool schemas, plus a reserved output budget. Word counts and chars/4 estimates undercount exactly where it hurts (tables, code, IDs, non-English text), so the assembler thinks a chunk fits and the provider truncates — often from the right, which can eat the question itself. Cache per-chunk token counts (chunk + its rendered header) at index time; recount only the assembled whole.
- Instrument drop-by-rank as a first-class metric: for every request log an assembly manifest — included chunk IDs with rank and token cost, dropped chunk IDs with rank and reason code (oversized-skip, stop-at-oversized, dedupe, score-floor, budget-exhausted, reorder-trim), policy version, and per-section token totals. Aggregate drop rate by rerank position (rank 1, 2, 3-5, 6-10), admitted vs skipped counts, and cited-chunk position. Alert on rank-1/2 drop rate: any nonzero sustained rate is a sev-worthy silent failure because your best evidence is being withheld.
- Choose skip-vs-stop deliberately, it is a product decision about which evidence to withhold. Skip-oversized uses the budget fully and rescues smaller lower-ranked chunks, but breaks rank order and can fill the prompt with weak evidence while the best chunk is absent — dangerous when the oversized chunk is the answer. Stop-at-oversized preserves the relevance prefix and fails predictably, but one fat rank-1 chunk can waste most of the budget and starve everything below it. Neither is universally right; log which policy fired per request so quality can be sliced by policy.
- Better than either alone: a tiered policy. Reserve a protected evidence floor that history/tools cannot eat; if a top-2 chunk is oversized, compress or extract the relevant span from it (parent-document/section extraction) instead of dropping it whole; then skip-pack the remainder with a relevance floor so filler cannot crowd in; dedupe near-identical chunks before budgeting so duplicates do not consume the space rank 4-5 needed. Order last: budget/filter in rank order first, then apply lost-in-the-middle edge ordering to the survivors — never reorder then trim.
- Test assembly like code, because it is code: property tests that rank 1 survives for odd and even k, that budget smaller than one chunk fails loudly instead of returning empty context, that the rendered prompt token count never exceeds the model limit minus output reserve, and canary markers asserted on the wire payload (question present, citation IDs resolvable). Golden assembly tests: fixed reranked list + budget -> exact expected manifest, run in CI on every policy, tokenizer or model change; a model switch re-runs the position-accuracy and tokenizer checks.
- Close the loop in evals: add in-prompt recall and rank-1 drop rate to the release gate next to recall@k, slice answer quality by whether the gold chunk was in-prompt, and backfill the incident query (plus its paraphrases) into the golden set. Fix order: manifest logging first (see it), protected evidence floor + top-chunk extraction second (stop the loss), policy tuning third (optimise) — never tune the reranker for an assembly bug.

## Diagram

```text
Retrieved + reranked (recall@k)
        |
        v
Context assembly: budget + packing policy
        |
        v
Rendered prompt (in-prompt recall) -> answer + citations
```

## Worked example

Hypothetical numbers, labelled as such: window 8,192 tokens; system+tools 1,900; history 2,600; question 120; output reserve 1,000; separators/headers/citation tags ~40 per chunk. True evidence budget = 8,192-1,900-2,600-120-1,000 = 2,572 tokens. Reranked chunks (rendered, header included): rank1 2,900 (a long policy section), rank2 640, rank3 580, rank4 520, rank5 610. Stop-at-oversized: rank1 does not fit, pack stops, prompt carries ZERO evidence — the model answers from memory while recall@5 = 1.0. Skip-oversized: ranks 2+3+4+5 = 2,350 fit, answer is grounded but misses the controlling clause that only rank1 had. Tiered fix: extract the 700-token relevant span of rank1, then pack span+rank2+rank3+rank4 = 2,440 <= 2,572, gold evidence present with citations. Drop-by-rank dashboard over a hypothetical week: rank-1 drop rate 3.1% of requests, rank-2 1.4%, ranks 6-10 38% (expected, budget) — the 3.1% is the incident class; after the floor+extraction fix it falls to 0.2% (residual: permission-filtered chunks, correctly withheld and reason-coded).

## Alternates

- **Stop-at-oversized with a protected evidence floor.** Wins when rank order is trustworthy and evidence is homogeneous (support KB, similar chunk sizes): predictable prefix, no weak filler, simple to reason about. Loses when chunk sizes vary wildly — one fat rank-1 chunk starves the whole prompt.
- **Skip-oversized with relevance floor and span extraction for top ranks.** Wins with heterogeneous corpora (policies, manuals, tables) and multi-part questions needing several sources: budget fully used, gold span rescued. Loses if the relevance floor is mis-set — prompt fills with plausible noise and faithfulness drops.

## Traps

- Debugging the embedding model or reranker first: they already put gold at rank 1; the loss is downstream of the last metric you checked.
- Counting words or chars/4, or counting chunk text without separators, headers and citation tags — the assembler fits the chunk, the provider truncates the prompt.
- Reordering for lost-in-the-middle before trimming to budget: with even k, rank 1 can land last and be the first thing cut, while recall@k stays perfect.
- Treating skip-vs-stop as an implementation detail with no logging: you cannot slice quality by a policy you never recorded.
- Fixing by raising k or enlarging the window: more candidates into the same broken packer just changes which chunks get silently dropped, at higher cost.

## Follow-ups

**1. Rank 1 is oversized because chunking produced one giant section. Fix chunking, packing, or both?**
Both, sequenced: packing must be robust to any chunk size today (span extraction/compression for top ranks, protected floor); chunking fix (section-aware splits, max-token cap with overlap) reduces how often it fires. Re-chunking alone leaves the next fat chunk — from a table or appendix — silently dropped.

**2. How do you distinguish a correct drop (permissions, staleness) from a bug drop in the same metric?**
Reason codes in the manifest: permission-filtered and stale-version drops are policy, excluded from the alert numerator but still counted; oversized/stop/reorder drops of rank 1-2 are defects. Slice drop-by-rank by reason, never one blended rate.

**3. The provider truncates over-long prompts silently. How do you guarantee the question survives?**
Pre-flight token count of the rendered payload with the model's tokenizer, hard fail or degrade-by-policy before sending, question placed and reserved explicitly, canary assertion on the wire payload in tests; disable provider truncation where the API allows, or set max tokens so truncation cannot trigger.

**4. Skip-packing filled the budget with ranks 6-12 and answer quality fell. What guardrail?**
Relevance floor / score-gap cutoff for skip-fill, diversity constraint across sources, and a cap on how far down the ranking skip may reach; measure answer quality sliced by deepest rank admitted.

**5. You switch to a model with a different tokenizer and 4x window. What re-runs?**
Tokenizer-accurate counts everywhere (cached counts invalidated), golden assembly tests, position-accuracy curve (lost-in-middle profile differs per model), drop-by-rank baseline, and cost model — bigger window is not a packing policy.

**6. How do you prove the fix worked, beyond the one incident query?**
Rank-1/2 drop rate and in-prompt recall on production manifests before/after, golden-set answer quality sliced by gold-in-prompt, and a replay of historical failing requests through the new assembler comparing manifests.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Diagnosis of assembly loss (in-prompt recall vs recall@k) | 25 |
| Manifest + drop-by-rank instrumentation | 25 |
| Packing policy reasoning (skip/stop/extract) | 20 |
| Token counting + canary/property tests | 20 |
| Eval gate + communication | 10 |

## Closing

The headline is that retrieval metrics end where assembly begins, so a gold chunk can be reranked first and still never reach the model, invisibly. My approach is to make assembly a tested, observable stage: log a manifest of every included and dropped chunk with rank and reason, alert on rank-one and rank-two drop rate, and measure in-prompt recall next to recall at k. Count tokens with the real tokenizer on the rendered prompt, separators and headers included, with an output reserve, so the provider never truncates for you. Choose the packing policy deliberately — skip oversized to use the budget, stop to preserve rank order — and better, extract the relevant span from an oversized top chunk instead of dropping it, dedupe before budgeting, and order for attention only after trimming. Then lock it in with property tests: rank one survives odd and even k, tiny budgets fail loudly, and canaries prove the question is on the wire. That turns a silent failure into a dashboard number with an owner.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Shyam Sundar D, LinkedIn post 2026-12-28 (seed: context assembly after the last retrieval metric; drop rate by rerank position; skip-oversized vs stop-at-oversized), with similar posts by Dr Mahdi Habibi (reorder-then-trim cutting rank 1; wire-payload truncation) and Hasan Javed (admitted vs skipped chunks). No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dKj3vxh8
