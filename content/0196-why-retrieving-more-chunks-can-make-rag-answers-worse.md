---
title: Why retrieving more chunks can make RAG answers worse
group: AI Engineering
order: 196
---
# Why retrieving more chunks can make RAG answers worse

> Category: RAG / context quality · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your RAG system retrieves the top-20 chunks 'to be safe', yet answer quality is worse than a competitor's top-5 system and costs are higher. Explain the mechanisms by which extra context hurts, and redesign the retrieval-to-prompt path.

## Angle

From the author's 40-question AI engineering set; curated/practice item. Tests context-dilution mechanisms and two-stage retrieval design.

## Model solution — key points

- Distraction: near-miss chunks on related but wrong topics give the model plausible material to blend into the answer, so precision of the final context matters as much as recall of the candidate pool.
- Position effects: evidence buried in the middle of a long context is used less reliably than evidence near the start or end, so adding chunks can push the right passage into the dead zone.
- Conflict and staleness: more chunks raise the chance of including outdated or contradictory versions of a fact, and the model may average them instead of preferring the authoritative one.
- Cost and latency scale with prompt size: every extra chunk is paid on every query and lengthens prefill, so top-20 can cost several times top-5 for worse answers.
- Separate recall from presentation: retrieve broadly for candidate recall (for example top-50 with hybrid dense plus BM25), then rerank with a cross-encoder and present only the few best chunks to the model.
- Apply a relevance threshold and dedupe: drop chunks below a calibrated score, collapse near-duplicates, and prefer parent sections when a fragment lacks the context to be interpreted correctly.
- Order deliberately: place the strongest evidence first (and consider repeating key constraints at the end), keep citations attached to chunks, and instruct the model to answer only from supplied evidence or abstain.
- Prove it with an ablation: sweep final k (3, 5, 8, 20) on a labelled set measuring grounded accuracy, citation correctness, latency and cost per correct answer; pick k from data per query type if it varies.

## Worked example

Candidate recall@50 is 94%, but with top-20 presented directly, grounded accuracy is 71%. Adding cross-encoder reranking to top-5 with a score threshold raises grounded accuracy to 83% while cutting prompt tokens by roughly two-thirds, because distractors and stale duplicates no longer reach the model.

## Alternates — when each wins

- **Parent-document retrieval** — Use when small chunks match well but read poorly: match on child chunks, present the parent section.
- **Query-adaptive k** — Use when factoid and synthesis queries mix: classify intent and vary final k and reranking depth accordingly.

## Common traps

- Equating recall with answer quality and raising k whenever answers disappoint.
- Reranking with the same embedding similarity that produced the candidate list.
- No threshold, so irrelevant chunks are forced into every prompt including unanswerable queries.
- Ignoring chunk-boundary damage: the right fact split across chunks retrieves as two useless halves.
- Measuring only retrieval metrics and never end-answer groundedness.

## Follow-ups

- **Where do your first 50 evaluation questions come from?** — Real user queries and support tickets, documents' key facts, plus adversarial and unanswerable cases; label the supporting chunks so retrieval and generation can be scored separately.
- **Why does splitting a document in the wrong place break answers?** — Facts, tables or conditions separated from their context embed poorly and read incompletely; structure-aware and parent-child chunking keep interpretable units together.
- **When is larger k actually right?** — Multi-hop or synthesis questions needing evidence from many sources, with reranking and ordering to manage distraction; decide by query type from evals.
- **How do you handle unanswerable questions?** — Score thresholds plus abstention instructions and fallback search/human handoff; measure false-answer rate on deliberately unanswerable cases.
- **What does contextual compression add?** — Extracting only the relevant sentences from retrieved chunks reduces distraction and tokens, at the risk of dropping qualifiers; validate against full-chunk baselines.
- **How do you choose chunk size and overlap?** — Experiment on your corpus and query types with retrieval and answer metrics; smaller chunks sharpen matching, larger chunks preserve context, parent-child designs get both.

## Closing (60–90 seconds)

Retrieve wide for recall, present narrow for precision: the model's context is an attention budget, and every chunk must earn its place in it.

## Source

Paraphrased from: Sameer Bhardwaj — LinkedIn — [source post](https://www.linkedin.com/posts/sameer-bhardwaj1298_if-you-can-answer-30-of-these-40-questions-activity-7534114424484192256-Psow)
