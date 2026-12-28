---
title: With 1M-token context windows, why still build RAG?
group: AI Engineering
order: 197
---
# With 1M-token context windows, why still build RAG?

> Category: RAG / long-context economics · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A stakeholder argues that million-token context windows make retrieval obsolete: just stuff the whole corpus into the prompt. Make the engineering case for when RAG still wins, when long context genuinely is the better answer, and quantify the cost and latency difference.

## Angle

Seed question; dossier found the worked example via a Facebook repost and X mirror, not the original LinkedIn URL, so the source is labelled exactly that way. Tests quantified trade-offs, not RAG loyalty.

## Model solution — key points

- Do the token maths first: stuffing 1M tokens per query versus retrieving roughly 5K relevant tokens is about a 200x difference in input tokens; at an illustrative $3 per 1M input tokens and 10K queries a day, that is roughly $30,000 a day versus $150 a day before output tokens, and the gap scales with traffic.
- Latency follows prefill: the model must process the stuffed context before generating, so time-to-first-token and total latency grow with corpus size, while retrieval adds a small, roughly constant search step and keeps the prompt short.
- More context is not more accuracy: relevant evidence buried in a huge prompt suffers lost-in-the-middle effects and distraction from near-duplicate or outdated passages, whereas retrieval plus reranking concentrates the few passages that matter.
- Corpora outgrow any window: enterprise knowledge bases are far larger than 1M tokens and keep growing, so stuffing only defers the retrieval problem until the corpus crosses the limit, at which point you rebuild under pressure.
- Freshness and deletion favour retrieval: updating one document in an index is incremental, while a stuffed prompt must be reassembled and reprocessed, and removing a document's influence is trivial in an index but unverifiable inside a giant prompt.
- Access control and citations are structural in RAG: permission-filtered retrieval ensures users only see documents they may access and answers can cite exact chunks; a shared stuffed context leaks across permission boundaries and makes precise attribution harder.
- Concede the genuine long-context wins: small, stable corpora that fit comfortably, single-document deep analysis, and cases where global reasoning over the whole text matters more than pinpoint facts; prompt caching can also soften the cost argument for a fixed corpus reused across queries.
- Decide with a hybrid default: retrieve first, then use the long window generously for the retrieved set plus conversation and tool results; reserve full stuffing for bounded corpora where you have measured that it beats retrieval on quality per dollar.

## Worked example

Illustrative comparison at 10K queries/day and $3 per 1M input tokens: stuffing 1M tokens costs about $3 per query, $30,000/day. Retrieving 5K tokens costs about $0.015 per query, $150/day. Even if prompt caching cut the stuffed cost by 90%, it remains roughly 20x the retrieval cost, with worse latency and no permission filtering.

## Alternates — when each wins

- **Cache-first stuffing** — Use for a fixed, public, sub-window corpus with high query reuse: cache the corpus prefix and skip retrieval, with measured quality parity.
- **Retrieve-then-expand** — Use when answers need surrounding context: retrieve precise chunks, then expand to parent sections inside the long window.

## Common traps

- Arguing from context-window marketing instead of per-query token economics at real traffic.
- Claiming long context removes hallucination; distraction and stale passages still mislead.
- Ignoring access control: one stuffed corpus cannot respect per-user permissions.
- Refusing to concede any case where stuffing wins, which reads as dogma.
- Forgetting prompt caching, which is the strongest counter-argument and must be addressed.

## Follow-ups

- **Prompt caching makes the stuffed corpus cheap after the first query. Does your case collapse?** — No: caching helps only for an identical, stable prefix, still leaves latency, permission, freshness and distraction problems, and cache pricing/retention varies; quantify the cached price rather than assuming free.
- **When would you skip RAG entirely?** — Small stable corpus, low query volume, single-document analysis, or prototypes where retrieval infrastructure costs more than the token waste; state the corpus size and traffic thresholds.
- **How do you combine long context with retrieval well?** — Retrieve a wider candidate set, rerank, then pass a generous but curated context with citations and ordering that puts key evidence early and late; measure quality against both pure approaches.
- **What breaks first as the corpus grows past the window?** — You are forced into chunk selection anyway, but without an index, ranking or evals; building retrieval early avoids an emergency redesign.
- **How do you measure whether stuffing or RAG answers better?** — Same golden questions, same model: compare grounded accuracy, citation correctness, latency and cost per successful answer, sliced by question type (pinpoint fact vs global synthesis).
- **Does a bigger window help agents even if RAG stays?** — Yes: room for tool results, plans, memory and retrieved evidence in one trajectory; the window is working memory, retrieval is the library.

## Closing (60–90 seconds)

Long context is working memory, not a knowledge base: retrieval wins on cost, latency, freshness, permissions and citations at scale, and I would stuff only when the corpus is small, stable and measured to be better that way.

## Source

Paraphrased from: Kalyan KS — LinkedIn author (post via Facebook repost; original LinkedIn URL not in dossier) — [source post](https://www.facebook.com/reel/1549737840383997/)
