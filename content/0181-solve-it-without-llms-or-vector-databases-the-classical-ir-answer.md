---
title: Solve it without LLMs or vector databases: the classical IR answer
group: AI Engineering
order: 181
---
# Solve it without LLMs or vector databases: the classical IR answer

> Category: RAG / classical IR · Difficulty: hard · Company: Not named in source · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A hiring manager asks you to design document search and question answering for a bounded internal corpus without using LLMs or vector databases. Show how far classical information retrieval and rules can go, where they break, and how you would decide whether the LLM version is worth it.

## Angle

Hiring-manager perspective post; his favourite probe is solving without LLMs/vector DBs. Tests whether the candidate knows the pre-LLM toolbox and can justify AI spend.

## Model solution — key points

- Start with the corpus and queries: bounded internal documents with known vocabulary (policies, manuals, tickets) are exactly where lexical search shines; characterise query types before choosing technology.
- Build strong lexical retrieval: inverted index with BM25 ranking, stemming/lemmatisation, synonyms and acronym expansion, phrase and field-weighted search (title and headings over body), and typo tolerance via edit-distance or n-gram matching.
- Use structure aggressively: metadata filters (department, date, document type, permissions), faceted navigation, and passage extraction that returns the best-matching section with highlighting rather than a generated paragraph.
- Answer with templates and rules where the domain allows: FAQ matching, intent classification with a small classical model, entity extraction via regex/dictionaries for IDs and dates, and deterministic answers assembled from retrieved fields.
- Exploit feedback signals: click-through and dwell data to learn ranking tweaks, query logs to find zero-result searches and add synonyms, and curated best-bets for the top recurring questions.
- State the breaking points honestly: paraphrase and vocabulary mismatch beyond synonym lists, multi-hop synthesis across documents, conversational follow-ups, and questions whose answer must be composed rather than located.
- Compare on total cost of ownership: classical IR is cheap, fast, explainable and permission-friendly, with no per-token cost or hallucination surface; the LLM version must beat it on measured task success, not demo appeal.
- Propose the hybrid decision rule: ship classical first as the baseline and fallback, add embeddings/LLM generation only for query classes where evals show lexical failure, and keep citations to retrieved passages either way.

## Worked example

For 50K internal policy documents, BM25 with field weighting, synonym expansion and permission filters returns the correct section in the top-3 for most known-item and policy-lookup queries at millisecond latency and near-zero marginal cost. The residual failures cluster on paraphrased 'how do I...' questions, which is precisely the slice where a grounded LLM layer is then justified and measured.

## Alternates — when each wins

- **Hybrid lexical plus dense retrieval** — Use when vocabulary mismatch is proven: BM25 and embeddings fused, still with extractive answers before adding generation.
- **Classical search with LLM summarisation only** — Use when finding is solved but reading is the pain: retrieve classically, summarise top passages with citations.

## Common traps

- Treating 'no LLM' as a trick and sneaking embeddings back in without acknowledging it.
- Underestimating BM25 plus synonyms, metadata and curation on bounded corpora.
- Ignoring permissions, freshness and explainability where classical IR is stronger.
- No baseline metrics, so the LLM version's value can never be proven.
- Claiming classical IR synthesises multi-document answers it cannot compose.

## Follow-ups

- **How would you estimate and reduce the cost of the LLM version?** — Tokens per query by stage, retrieval narrowing, caching, small-model routing, and cost per successful task versus the classical baseline.
- **When would you self-host LLMs instead of using an API?** — Data residency, predictable high volume, latency/control needs, weighed against GPU operations, patching and model-quality gaps.
- **How do you replace an embedding model and backfill with no downtime?** — Dual-index with versioned collections, shadow evaluation, alias cutover, and rollback; never mix embedding spaces in one index.
- **Explain tokenisation and embeddings from scratch.** — Subword units from merge statistics; embeddings as learned vectors where distance encodes similarity, trained so related contexts land nearby.
- **Where do latency-versus-quality trade-offs bite hardest?** — Reranking depth, context size, model choice and agent steps; measure quality per millisecond and per dollar on the same eval set.
- **Design ingestion-to-serving end to end. Where are the bottlenecks?** — Parsing quality, chunking, embedding throughput, index freshness, retrieval latency and generation prefill; instrument each stage separately.

## Closing (60–90 seconds)

The classical baseline is the control group for every AI claim: if BM25, structure and curation solve most queries cheaply, the LLM must earn its place on the measured remainder.

## Source

Paraphrased from: Shantanu Ladhwe — LinkedIn — [source post](https://www.linkedin.com/posts/shantanuladhwe_many-wouldnt-like-this-if-im-hiring-for-share-7436009377125425152-wNPc)
