---
title: Right document retrieved, wrong answer: debug the enterprise search
group: AI Product Manager
order: 178
---
# Right document retrieved, wrong answer: debug the enterprise search

> Category: RAG / debugging · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your enterprise knowledge-search assistant retrieves the correct document, yet users still get wrong answers. How do you debug it and decide what to fix first?

## Angle

Retrieval success is not answer success: isolate chunking, context assembly, generation and presentation before blaming the model.

## Model solution — key points

- Reproduce with logged traces: query, retrieved chunks with scores, assembled context, prompt, model output and citations for failing cases.
- Check whether the right passage survived chunking and ranking into the final context — correct document, wrong chunk (or truncated table/footnote) is the classic failure.
- Inspect context assembly: ordering, duplication, stale versions, permission-filtered snippets and lost-in-the-middle effects from over-stuffing.
- Test generation in isolation: give the model only the gold passage — if it still errs, fix prompting/grounding/model; if it succeeds, the bug is upstream.
- Verify citations actually support each claim; require quote-then-answer or citation-constrained generation for high-stakes answers.
- Build a regression eval split by stage (retrieval recall, context precision, answer faithfulness) so each fix is attributable.
- Prioritise by failure frequency × user harm, and add abstention ('not found in sources') when evidence is thin.

## Worked example

Illustrative: traces may show the policy PDF retrieved at rank 1 but the effective-date table split across chunks, so the model answers from an older paragraph — parent-document retrieval or table-aware chunking fixes more than a model upgrade.

## Alternates — when each wins

- **Extractive answers** — Quote passages with links when faithfulness matters more than fluency.
- **Agentic multi-hop** — When answers need synthesis across documents, plan-retrieve-verify beats single-shot RAG — at higher cost/latency.

## Common traps

- Swapping the LLM before isolating which stage fails.
- Celebrating retrieval recall while answers remain unfaithful.
- Stuffing more chunks into context and worsening distraction.
- No stage-level evals, so every fix is a guess and regressions are invisible.

## Follow-ups

- **How do you measure retrieval vs generation quality separately?** — Recall@k/context precision for retrieval; faithfulness and answer relevance against gold passages for generation.
- **Conflicting documents: which wins?** — Source-of-truth hierarchy, recency/version metadata, and surfacing the conflict instead of silently picking one.
- **Permissions: user sees answer from a doc they cannot open?** — Filter at retrieval time by ACL, never post-filter answers; test with canary documents.
- **When do you add reranking or query rewriting?** — When gold chunks rank below the context cut-off or user phrasing mismatches document language — prove with traces.
- **Hallucination rate target for internal search?** — Tie to stakes: HR policy vs casual lookup; pair with citations and abstention.
- **Freshness: doc updated, answer stale?** — Incremental re-indexing, version-aware chunks and cache invalidation tied to document updates.

## Closing (60–90 seconds)

I would debug stage by stage with traces and stage-level evals, fix the largest failure class first, and require citations or abstention — because a correct document in the index is not a correct answer on screen.

## Source

Paraphrased from: Svetlin Denkov (LinkedIn curated AI PM questions post; note a near-identical list by Atiq Rehman exists — not independent corroboration; paraphrased) — [source post](https://www.linkedin.com/posts/svetlindenkov_another-one-for-my-product-colleagues-and-activity-7481053108140175361-PrpE)
