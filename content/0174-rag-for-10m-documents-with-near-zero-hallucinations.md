---
title: RAG for 10M documents with near-zero hallucinations
group: System Design
order: 174
---
# RAG for 10M documents with near-zero hallucinations

> Category: AI system design / RAG · Difficulty: very hard · Company: — · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

How would you design a RAG system that can handle 10 million documents with near-zero hallucinations?

## Angle

Reported own-interview question; distinct from existing multi-tenant RAG title by scale+hallucination bar. Near-neighbour flagged.

## Model solution — key points

- Diagram: Ingestion: sources -> parse/OCR -> chunk (structure-aware) -> embed + BM25 index -> vector DB (sharded) + doc store with ACL metadata. Query: auth -> hybrid retrieval (vector+keyword, ACL-filtered) -> rerank -> confidence gate -> grounded generation with citations -> validation -> answer/refusal; eval + observability loop.
- Honest framing: near-zero cannot be guaranteed; design for measurable faithfulness, refusal when evidence weak, citations to spans.
- Hybrid retrieval + cross-encoder reranking; chunking by document structure with metadata (source, date, ACL, version).
- Confidence/source-quality gate: low retrieval score or conflicting sources -> clarify/refuse/escalate, never free-generate.
- Continuous eval: golden set, faithfulness/retrieval metrics, sampled human review, regression gate on index/model changes.
- Scaling: 10M docs -> sharded vector index (by tenant/collection), incremental ingestion with versioning/deletion propagation to embeddings; query path scales stateless, reranker is latency/cost bottleneck — cascade cheap-to-expensive.
- AWS/GCP/Azure: AWS: S3 + ECS ingestion + OpenSearch/Bedrock Knowledge Bases + Aurora pgvector option + ElastiCache. GCP: Cloud Storage + Dataflow/Cloud Run + Vertex AI Search/Vector Search + AlloyDB. Azure: Blob + Container Apps + Azure AI Search + Cosmos DB. LLM via Bedrock/Vertex/Azure OpenAI or self-hosted.

## Worked example

If avg doc = 10 chunks, 10M docs = 100M vectors; at 1024 dims fp16 ~200GB raw vectors before index overhead — shard/quantise (PQ/binary) and state recall trade-off.

## Alternates — when each wins

- **Fine-tuning instead** — Behaviour/style, not fresh facts; combine with RAG for knowledge.
- **Long-context stuffing** — Small corpus only; cost/latency/attention dilution at 10M docs.

## Common traps

- Promising zero hallucinations.
- Vector-only retrieval missing exact terms/IDs (need hybrid).
- ACL checked after retrieval — leaks via citations/context.
- No deletion/version propagation: stale docs keep answering.

## Follow-ups

- **Document deleted/updated?** — Tombstone + delete vectors by doc_id, version-filter retrieval, cache invalidation.
- **Multi-hop question?** — Iterative retrieval/decomposition with hop budget and evidence tracking.
- **Tables/images in PDFs?** — Layout-aware parsing, table serialisation, multimodal embeddings where needed.
- **Latency p95 2s?** — Cache embeddings/results, smaller reranker, streaming answer, prefetch.
- **Cost per query exploding?** — Route simple queries to small model, trim context, semantic cache with ACL-safe keys.
- **Prove improvement after change?** — Offline golden eval + online A/B with faithfulness guardrails.

## Closing (60–90 seconds)

Retrieval quality, confidence gating, citations and continuous eval — that is the credible path toward near-zero, with refusal as a feature.

## Source

Paraphrased from: Laxman Pratap Singh (LinkedIn post) — [source post](https://www.linkedin.com/posts/laxmanpratapsingh_generativeai-rag-llm-activity-7536993292274700288-jVok)
