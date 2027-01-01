---
title: 'Answers are buried in 300-page contracts: diagnose long-document retrieval and redesign chunking, rerank weighting, context ordering and compression'
group: Latest — Dec 2026 update
order: 351
---
# Answers are buried in 300-page contracts: diagnose long-document retrieval and redesign chunking, rerank weighting, context ordering and compression

> AI engineering / system design · practice-style, company — · RAG patterns sweep 2026-12-31

## Definition

**Practice-style question (company —, not reported as asked anywhere).
Your RAG system answers questions over 300-page contracts and regulatory
filings. Recall looks fine in offline tests, yet production answers miss
the controlling clause, cite a superseded amendment, or quote a definition
from the wrong section. A stakeholder proposes "attention-based RAG" from
a listicle. Diagnose where long-document retrieval actually fails, then
redesign chunking, rerank weighting, context ordering and compression —
and say what "attention-based" honestly means in production.**

> Evidence note: seed Palanisamy Ramasamy, https://lnkd.in/p/dBVAHG2g
> (framing only, nothing copied, author claims unverified; vendor promo;
> recycled 10-pattern template). There is **no canonical general method**
> called "attention-based RAG" meaning "prioritise chunks by attention" —
> every transformer already attends over retrieved context. Nearest real
> work: REALM (Guu et al. 2020, retrieval trained during pre-training — a
> different thing) and AttentionRAG (Fang et al. 2025, attention-guided
> context *pruning*, up to 6.3× compression, ~10% better than LLMLingua
> methods on LongBench/Babilong — narrow, cite it as pruning, not as the
> listicle pattern). The production content hiding under the label is
> reranking, passage weighting, context ordering and compression, unified
> below. Hypothetical numbers labelled. Cross-links: hybrid vector+graph
> 0220, citation audit 0312/0321; SD composition page 0541.

## Answer points

- **Name the failure precisely before redesigning.** Long-document failure
  is rarely "the model didn't attend". Split a labelled sample into:
  chunk-boundary failures (clause split across chunks, definition separated
  from its use), structure failures (amendment vs original, exhibit vs
  body, defined terms), ranking failures (controlling clause retrieved but
  ranked below boilerplate), position failures (right chunk in context but
  lost in the middle), and version failures (superseded text retrieved
  because it is lexically similar). Each has a different fix; "attention"
  fixes none of them by itself.
- **Chunk by document structure, not by token count.** Parse hierarchy
  (part → article → section → clause), keep defined terms attached or
  resolvable, never split a clause from its exceptions/provisos, carry
  metadata on every chunk (document, section path, page, effective date,
  amendment status, party). Parent-child retrieval: search small clause
  chunks, return the parent section so the model sees conditions and
  carve-outs. Fixed 500-token windows over contracts are the original sin
  this question is testing for.
- **Hybrid retrieval with exact-term respect.** Contracts are full of
  defined terms, section numbers and party names that dense embeddings
  blur: BM25 + dense fused by RRF, metadata filters for effective
  version/date/party applied *before* ranking, and query expansion that
  resolves defined terms ("the Facility" → its definition clause) rather
  than generic synonym expansion.
- **Rerank weighting is the honest "attention" layer.** A cross-encoder
  reranker scores query–passage pairs jointly — this is passage
  prioritisation with a measurable objective, unlike reading attention
  weights off the generator (attention ≠ explanation; weights are not a
  faithful relevance audit). ColBERT-style late interaction is the cheaper
  middle ground when cross-encoder latency/cost binds. Weight by more than
  relevance: controlling-clause signals (section type, amendment recency,
  specificity) enter as calibrated features, and near-duplicate
  boilerplate is diversity-penalised so five copies of a recital cannot
  crowd out the operative clause.
- **Context ordering fights lost-in-the-middle.** Models use evidence at
  the start and end of long contexts more reliably than the middle.
  Order selected chunks by utility with the strongest evidence first and
  last (or grouped by section with headers when coherence matters more),
  cap total context by utility-per-token knapsack rather than stuffing
  top-20, and test position sensitivity on your own labelled set instead
  of assuming the effect size from a paper.
- **Compression is priced pruning, not free context.** LLMLingua-style or
  AttentionRAG-style pruning can cut context several-fold, but in legal
  text deleting a "not", a date or a proviso inverts meaning: compress
  only low-risk spans (recitals, boilerplate), never operative clauses;
  keep citations pointing at uncompressed source text; measure answer
  quality and citation precision with compression on/off per document
  class. Fixing chunking and reranking first usually buys more than
  compression — compression is for when the cap still binds.
- **Version and amendment handling is a correctness feature.** Effective-
  date and supersession metadata, amendment chains resolved at ingestion,
  retrieval restricted to the governing version unless the question asks
  historically, and citations that show document + section + page +
  effective date so a human can verify in seconds. Citing a superseded
  amendment confidently is worse than abstaining.
- **Evaluate by slice, not by average.** Golden set stratified by document
  length, clause position (early/middle/late), defined-term dependence,
  amendment involvement; metrics: recall@k of the controlling clause,
  answer correctness, citation precision/recall (ALCE-style entailment),
  abstention quality. Averages hide exactly the buried-clause failures
  this system exists to prevent.

## Diagram

```text
300-page contract -> structure-aware parse (hierarchy, defined terms, amendments)
                  -> clause chunks + metadata (section path, page, effective date)
Query -> defined-term resolution -> hybrid BM25+dense (version-filtered)
      -> cross-encoder rerank (relevance + controlling-clause features, dedupe)
      -> utility-per-token selection -> ordering (strongest first/last)
      -> generate with section/page citations -> entailment check -> answer or abstain
```

## Worked example and maths

Hypothetical: 2,000 contracts averaging 300 pages; naive fixed chunking
produces ~1.2M chunks with clauses split at window boundaries. Offline
recall@10 = 0.91 looks healthy, but slice analysis shows controlling-clause
recall of 0.62 when the clause sits mid-document and 0.55 when an amendment
exists — the average was hiding the product. Redesign: structure-aware
clause chunks (~40% fewer, each with section path + effective date),
parent-section return, version filter before ranking, cross-encoder rerank
of top-50 → top-8, utility-per-token selection into a 6k-token context,
strongest-first/last ordering. Hypothetical result on the same golden set:
mid-document slice recall@8 0.62 → 0.88, amendment slice 0.55 → 0.90,
citation precision 0.71 → 0.93, at +38% retrieval cost per query — funded
by dropping context from 12k stuffed tokens to 6k selected tokens, so
generation cost falls more than reranking adds.

$$\text{select: } \max \sum_i x_i u_i \ \text{s.t.}\ \sum_i x_i t_i \le T_{\text{budget}}, \qquad u_i = f(\text{rerank}_i, \text{section type}, \text{recency}) - \lambda \cdot \text{redundancy}_i$$

$$\text{RRF}(d) = \sum_{\text{rankers } r} \frac{1}{60 + \text{rank}_r(d)}$$

## Decision table

| Symptom | Likely cause | Fix first |
|---|---|---|
| Clause found, proviso missing | Chunk split clause from exception | Structure-aware chunking, parent return |
| Cites superseded amendment | No version metadata/filter | Effective-date filter, amendment chains |
| Right chunk retrieved, answer ignores it | Lost-in-the-middle / context stuffing | Utility-per-token cap, ordering, fewer chunks |
| Boilerplate crowds out operative clause | Duplicate near-identical chunks | Dedupe + diversity penalty, section-type features |
| Defined term answered generically | Term not resolved to definition | Defined-term resolution at query + ingestion |
| Exact section number not found | Dense-only retrieval | BM25 hybrid, exact-term respect |
| Context cost exploding | Top-k stuffing, no selection | Knapsack selection; compression only on low-risk spans |

## Follow-ups with pointers

- Stakeholder insists on "attention-based RAG" by name? → Explain there
  is no canonical method under that label; offer the real mechanisms
  (cross-encoder weighting, ordering, pruning — AttentionRAG cited
  correctly as pruning) and let measurements choose.
- Why not just use a 1M-token context window and skip retrieval? → Cost
  paid per query forever, lost-in-the-middle worsens, version filtering
  and citation precision get harder, latency grows; test it on the golden
  set — sometimes it wins for a single document, rarely for a corpus.
- Cross-encoder reranking is too slow/expensive at your volume? →
  ColBERT late interaction, smaller reranker, rerank fewer candidates
  after better first-stage recall, cache by query class; measure the
  recall/latency trade per slice.
- Compression vendor claims 6× smaller context, same quality? → That
  figure is AttentionRAG-style pruning on LongBench/Babilong, not your
  contracts; pilot on recitals only, never operative clauses, with
  citation precision as the kill metric.
- Two clauses genuinely conflict? → Surface both with section/page/date
  citations and the conflict, abstain from picking silently; precedence
  rules (amendment over original, specific over general) encoded as
  metadata, not vibes.
- How do you prove the redesign worked? → Same golden set, slice metrics
  before/after, ablation per change (chunking vs rerank vs ordering),
  cost per correct cited answer.
- New amendment arrives mid-quarter? → Ingestion resolves supersession,
  index updates incrementally, caches keyed by document version, answers
  cite effective dates so stale citations are detectable.

## Alternates

- **Graph over clauses:** defined-term and cross-reference graph with
  bounded traversal when questions follow references ("subject to
  Section 9.2") — justified by reference-chasing failures, not by default.
- **Long-context per-document mode:** for a single contract under review,
  full-document context with section-anchored citations can beat retrieval;
  price it per review, not per corpus query.
- **Extractive-first answering:** return the controlling clause verbatim
  with a short synthesis — often the right product for legal users, and
  citation precision becomes trivially auditable.

## Traps

- Treating generator attention weights as a relevance explanation or audit
- Fixed token-window chunking over structured legal documents
- Stuffing top-20 chunks and calling the middle "context"
- Compressing operative clauses; deleting negations/dates/provisos
- No version/amendment metadata — confident citation of superseded text
- Averaged recall hiding mid-document and amendment slices
- Dense-only retrieval over defined terms and section numbers
- Quoting AttentionRAG/LLMLingua compression numbers as contract results

## Deployment — AWS / GCP / Azure

Ingestion/parse: Textract + custom structure parser / Document AI /
Azure AI Document Intelligence, with hierarchy and amendment metadata
preserved into the index. Hybrid retrieval + rerank: OpenSearch + Bedrock
Knowledge Bases rerank / Vertex AI Search or AlloyDB pgvector + ranking /
Azure AI Search hybrid + semantic ranker. Cross-encoder or ColBERT
reranker self-hosted on SageMaker/EKS, Vertex/GKE, Azure ML/AKS when
managed ranking is insufficient. Generation with section/page citations
and entailment checking in your orchestration layer; evidence store with
document version keys (S3/GCS/Blob with versioning). Verify service
limits (document size, chunking controls, rerank depth) per cloud before
committing — managed chunkers often cannot express clause-aware rules, so
custom ingestion is the norm for contracts.

## Rubric /100

Diagnosis by failure slice 20 · structure-aware chunking + metadata/version
handling 25 · rerank weighting + ordering + honest "attention" framing 20 ·
compression limits and cost maths 15 · slice evaluation + citation metrics
10 · deployment and traps 10.

## Sources

- Guu et al. 2020, REALM — https://arxiv.org/abs/2002.08909
- Fang et al. 2025, AttentionRAG — https://arxiv.org/abs/2503.10720
- Jiang et al. 2023, LLMLingua — https://arxiv.org/abs/2310.05736
- Gao et al. 2023, ALCE — https://arxiv.org/abs/2305.14627
- Cormack et al. 2009, RRF (SIGIR) — hybrid-search fusion
- Seed (framing only): https://lnkd.in/p/dBVAHG2g
