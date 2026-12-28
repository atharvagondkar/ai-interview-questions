---
title: Prove retrieval quality at a customer with no labelled data
group: Forward Deployed Engineering
order: 170
---
# Prove retrieval quality at a customer with no labelled data

> Category: Evals / RAG · Difficulty: hard · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You've deployed RAG over a customer's documents and they ask: 'How good is retrieval, actually?' There is no labelled dataset and their experts are busy. How do you measure retrieval quality, separate retrieval failure from generation failure, and set a bar you can defend at renewal?

## Angle

Evaluation without a golden set: bootstrap labels from real usage, isolate the failing layer.

## Model solution — key points

- Split the question first: retrieval quality (did the right chunks come back?) is measured separately from answer quality (did generation use them faithfully?). Conflating them means every fix is a guess.
- Bootstrap a golden set from reality: mine real user queries from logs/pilot usage, have domain experts label only the top-k candidates (fast, bounded effort — 100-200 queries beats 0), and include the nasty slices: acronyms, versioned docs, near-duplicate policies, questions with no answer in the corpus.
- Use graded relevance and rank-aware metrics (recall@k, MRR, nDCG) on that set, reported per slice, not one blended average that hides the failing department's documents.
- Add label-free signals for scale: LLM-judged relevance/faithfulness calibrated against the human-labelled subset (report judge-vs-human agreement), citation coverage, 'no-answer' rate, and user feedback (thumbs, reformulations, abandonment) — triangulated, none trusted alone.
- Diagnose by layer with ablations: oracle test (feed the known-right chunk — if the answer is still wrong, it's generation/prompting), chunking/embedding/hybrid-search/reranker swaps measured on the same frozen set, so every change has a before/after number.
- Set the bar commercially: agree target recall@k and faithfulness per use case with the customer, wire the eval into CI so corpus or model changes can't silently regress, and re-label a fresh sample quarterly as documents drift.

## Worked example

Support-knowledge RAG, no labels. 150 real queries from pilot logs, experts grade top-5 chunks in two 45-minute sessions. Baseline recall@5 = 0.71 overall but 0.48 on versioned policy docs (old versions outranking new). Metadata filter on effective-date + hybrid search lifts that slice to 0.83 and overall to 0.86; oracle test shows generation was fine all along. The per-slice table, not a vibe, is what gets signed off.

## Alternates — when each wins

- **Click/feedback-only measurement** — When expert time is truly zero: implicit signals plus sampled audits, labelled honestly as weaker evidence.
- **Retrieval-free baseline** — For small, stable corpora: long-context or curated FAQ may beat RAG — measure both on the same set before committing.

## Common traps

- Reporting answer-quality scores as 'retrieval quality' — you can't fix what you haven't isolated.
- Building the golden set from synthetic questions only; they flatter the system and miss real phrasing.
- One blended average hiding a broken slice (one department, one doc type, one language).
- Trusting an LLM judge that was never calibrated against human labels.

## Follow-ups

- **Experts disagree on relevance labels. Is the set useless?** — Measure inter-rater agreement, adjudicate disagreements into labelling guidelines — disagreement usually reveals ambiguous docs worth fixing.
- **Retrieval is great but users still say answers are wrong. Where do you look?** — Generation faithfulness, stale source docs, permissions filtering removing the right chunk, or the answer existing but buried — check citations vs claims.
- **How do you handle questions whose answer isn't in the corpus?** — Include no-answer cases in the set, measure abstention precision/recall, tune the threshold so it says 'not found' instead of hallucinating.
- **Corpus doubles after an acquisition. What breaks first?** — Near-duplicates and conflicting versions; re-run the frozen set plus a new slice, watch recall per source system.
- **Customer wants a single quality number for the exec deck. What do you give?** — A small scorecard: recall@k, faithfulness, no-answer handling, user satisfaction — with the weakest slice named, not averaged away.
- **How often do you re-measure in production?** — Continuous: sampled live queries judged weekly, full golden-set run on every index/model change, drift alert on score movement.

## Closing (60–90 seconds)

No labels doesn't mean no measurement. Bootstrap a golden set from real queries, measure retrieval separately from generation, report per slice, and gate changes on it — that's a quality claim a customer can renew on.

## Source

Paraphrased from: Reshma Sriraman (LinkedIn, 2026-11-10): FDE probes — how do you measure retrieval quality; execution/evaluation/orchestration frame — [source post](https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K)
