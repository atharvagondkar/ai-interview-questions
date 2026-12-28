---
title: You deleted the PDF from the knowledge base — why can RAG still answer from it?
group: AI Engineering
order: 198
---
# You deleted the PDF from the knowledge base — why can RAG still answer from it?

> Category: RAG / deletion and consistency · Difficulty: medium · Company: Not named in source · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A document is deleted from your knowledge base, yet the RAG assistant still answers questions using its contents. Explain why, design deletion so it actually works across chunks, indexes and caches, and say how you would prove to a customer or regulator that the content is gone.

## Angle

Author-reported own interview question; company unnamed. Tests data-lifecycle thinking that happy-path RAG demos skip.

## Model solution — key points

- Name the root cause: deleting the source file does not delete its derived artefacts — chunks and their embeddings remain in the vector database, so retrieval still finds and the model still uses them.
- Design for deletion at ingestion: tag every chunk with document_id, version, tenant and source metadata, so all derived vectors for a document can be enumerated and removed deterministically rather than searched for by similarity.
- Delete across every copy: primary vector index, replicas, lexical/BM25 index, chunk store, semantic/answer caches, and any fine-tuning or evaluation datasets that ingested the document; a tombstone record prevents re-ingestion from resurrecting it.
- Handle updates as delete-plus-insert with versions: when a document changes, remove or supersede old-version chunks atomically via index versioning/alias switch, so answers never mix old and new policy text.
- Mind the model itself: content the base model memorised in pretraining or fine-tuning cannot be reliably unlearned by deleting files; be honest about that boundary and avoid training on deletable customer data in the first place.
- Prove deletion: query the index by document_id expecting zero chunks, run probe questions whose answers existed only in that document expecting abstention, and produce an audit log of deletion jobs across stores with timestamps.
- Set expectations on timing: define propagation SLAs across replicas and caches, expose deletion status to customers, and treat 'deleted' as a verifiable state, not a button click.
- Prevent recurrence: lifecycle policies tying source retention to index retention, orphan-chunk sweeps that reconcile index contents against the document registry, and alerts when they diverge.

## Worked example

Ingestion tags 214 chunks from the PDF with document_id and version. On deletion, a job removes those vectors from primary and replica indexes, purges the lexical index and semantic cache entries citing it, writes a tombstone, then verification queries by document_id return zero and probe questions abstain. The audit log shows each store's confirmation, which is what you show the customer.

## Alternates — when each wins

- **Soft-delete with tombstone filtering** — Use when immediate physical deletion is expensive: filter tombstoned chunks at query time, then physically purge on a schedule with verification.
- **Per-tenant index isolation** — Use for strict customer separation: deletion or offboarding becomes dropping a tenant index, at higher operational cost.

## Common traps

- Deleting the source file and assuming derived embeddings vanished with it.
- Chunks with no document_id metadata, making targeted deletion impossible.
- Forgetting caches, replicas and the lexical index.
- Promising removal from model weights you cannot deliver.
- No verification probes or audit trail after deletion.

## Follow-ups

- **How do you build a basic RAG live in 20 minutes, and what do you deliberately skip?** — Parse, chunk, embed, store, retrieve, grounded prompt with citations; skip reranking, evals and lifecycle features explicitly and name them as production gaps.
- **How do you choose chunk size and overlap?** — Experiment against retrieval and answer metrics on representative queries; structure-aware chunking usually beats fixed-size on real documents.
- **How do you evaluate retrieval quality?** — Labelled queries with relevant chunks: recall@k, MRR/NDCG, plus end-answer faithfulness so retrieval gains translate to user value.
- **A document is updated hourly. How do you keep the index consistent?** — Versioned incremental ingestion, atomic alias switches, cache invalidation and answers citing the version in force.
- **How do access-control changes propagate to retrieval?** — Permission metadata on chunks enforced at query time, with re-indexing or ACL updates when roles change and tests for leakage.
- **What about backups containing deleted content?** — Retention-bounded backups with documented expiry, restore procedures that re-apply tombstones, and honest disclosure of the window.

## Closing (60–90 seconds)

Deletion is a data-lifecycle feature, not a file operation: tag every chunk at ingestion, purge every derived copy, and prove absence with probes and audit logs.

## Source

Paraphrased from: Soumyajit Saha — LinkedIn — [source post](https://www.linkedin.com/posts/soumyajit-saha-9b4186191_rag-genai-activity-7500787225295564800-hVOR)
