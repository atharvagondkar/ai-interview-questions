---
title: 'Support copilot over manuals, tickets and policies that contradict each other: authority tiers, effective-date precedence, ACL-filtered hybrid retrieval, cited-or-abstain'
group: System Design
order: 299
---

# Support copilot over manuals, tickets and policies that contradict each other: authority tiers, effective-date precedence, ACL-filtered hybrid retrieval, cited-or-abstain

> Category: Enterprise RAG / authority & ACL design · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the advanced RAG hybrid-search sweep (seed Sujan Kumar Reddy Vuyyuru, 2026-12-27; creator claims author-claimed/unverified). Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Design a support copilot for a large enterprise. The corpus mixes product manuals, resolved incident tickets and internal policies across products, regions and versions; sources contradict each other, some are stale, and access is permissioned by team and customer tier. Answers must cite sources, abstain or escalate when evidence conflicts or is inadequate, and never leak restricted documents. Walk through ingestion, retrieval, conflict policy, generation, evaluation and deployment.

## Angle

relevance is not authority: hybrid retrieval finds candidates, but a designed authority/conflict policy (source tiers, effective dates, applicability), ACL pre-filtering with selectivity awareness, and cited-or-abstain generation decide what may be answered

## Model solution — key points

- Clarify and bound the problem. Products/regions/versions, who asks (agent, customer, internal), stakes of a wrong answer (billing, safety, compliance), freshness SLO per source type, latency and cost budgets, and what abstain/escalate means operationally (route to policy owner, create ticket, hand to human agent with evidence pack). State non-goals: the copilot does not invent policy and does not answer from restricted sources.

- Ingestion with authority metadata. Parse manuals/policies to section trees with heading-path inheritance; tickets as Q+A/resolution units; tables as row-with-header units; token-aware chunk budgets per document type. Every chunk carries source type and trust tier, product/region/tier applicability, version, effective-from/to dates, superseded-by links, owner, and normalized ACLs (allowed users/groups/tenant). Dedupe near-identical resolutions into clusters with an authoritative representative. Deletions and revocations propagate to both BM25 and dense indexes and caches.

- ACL-filtered hybrid retrieval. Identity is a first-class input: resolve groups per query (not from a long-lived token), push permission filters inside both BM25 and vector search before ranking (post-filtering collapses recall and leaks counts), and re-verify chunks before generation to close the revoke-between-retrieval-and-generation race. Choose the filter strategy by ACL selectivity — materialized authorized-ID pushdown for restricted users, in-index filtering for broad access — and measure Recall@k sliced by selectivity band. Denied counts stay server-side; abstention wording never confirms hidden documents exist.

- Fusion, diversity and rerank. BM25 for exact error codes/policy numbers (analyzer preserves identifiers as single tokens), dense for paraphrase, weighted RRF or convex fusion tuned on query-class slices, then near-duplicate cluster dedupe with per-document/per-source caps or MMR, then cross-encoder rerank. Authority and freshness enter as explicit ranking/policy inputs — tier, effective-date validity, applicability match — not as vibes in the prompt: expired or superseded evidence is excluded or demoted before generation.

- Conflict policy as a designed mechanism. Define precedence: applicable current policy/manual beats resolved ticket beats draft/wiki; newer effective date beats older within a tier; region/product/tier applicability gates before tier comparison. On material conflict between same-tier current sources, or conflict on a high-stakes action, abstain and escalate with both sources cited; on low-stakes conflict, answer with the conflict labelled and both citations shown. Partial coverage must not be filled unmarked — that is leakage, not helpfulness.

- Cited-or-abstain generation. Generate only from retrieved, authorized, in-date evidence; verify every citation against retrieved passages in code after generation and strip unverifiable citations; if nothing verifiable survives, refuse with sources checked and the next step. Zero retrievable chunks means the model is not called at all. Citation presence is not citation support — check support per material claim.

- Evaluation and operations. Labelled sets sliced by query class, source type, ACL selectivity band and tenant boundary; metrics Recall@k/nDCG per slice, citation-support rate, abstention precision and coverage, partial-coverage leakage rate, stale-source citation rate, revocation lag distribution, p95 latency including ACL resolution and rerank, tokens per supported answer. Boundary mutation tests: remove supporting chunk, truncate one retrieval branch, swap near-identical doc from another tenant, revoke mid-flight, inject stale contradictory chunk. Leak suite: restricted doc x unauthorized user x adversarial query, plus same-query/different-user golden pairs. Audit log every answer with user, query, doc IDs, scores and citations; canary releases on eval gates.

## Architecture

Ingestion assigns authority metadata (tier, applicability, effective dates, superseded-by, ACLs) and cluster ids; query path resolves identity/groups per query, runs ACL-filtered BM25 and dense arms in parallel, fuses, diversity-selects (cluster dedupe, caps, MMR), reranks, applies applicability/effective-date/tier precedence, packs context and generates cited-or-abstain with citation verification in code. Audit log per answer; eval gates and canary per release.

## Scaling

Sharded hybrid indexes with per-shard oversampling and global caps at merge; bounded MMR pool; selectivity-aware ACL strategy (authorized-ID pushdown for restricted users, in-index filtering for broad access); per-stage p95 budgets; revocation/deletion propagation to indexes and caches under a freshness SLO.

## Deployment — AWS / GCP / Azure

- **AWS:** OpenSearch (BM25 + k-NN, metadata filtering), ECS/Lambda selection service, SageMaker reranker endpoint, S3 ingestion; verify specifics.

- **GCP:** Vertex AI Search or AlloyDB pgvector, Cloud Run selection service, Vertex AI reranking, Dataflow ingestion; verify specifics.

- **Azure:** Azure AI Search hybrid with security trimming, Container Apps selection service, Azure ML reranker, Data Factory ingestion; verify specifics.

## Diagram

```text
Manuals + tickets + policies (tiers, dates, ACLs)
  -> ACL-filtered BM25+dense -> fusion -> diversity -> rerank
  -> applicability + effective-date + tier precedence
  -> cited answer | labelled conflict | abstain+escalate
```

## Worked example

Hypothetical numbers, labelled as such: a refund question retrieves a 2024 policy (30-day window, expired), the current 2026 policy (14 days, region EU), and three resolved tickets granting 30 days as goodwill. Applicability gates to EU, effective-date precedence excludes the expired policy, tier precedence puts current policy above tickets, and the answer cites the 2026 policy while labelling the ticket goodwill as exception-not-policy; had two current same-tier policies conflicted, the copilot would abstain and escalate to the policy owner with both cited. In eval, stale-source citation rate falls from a hypothetical 6% to under 1% after effective-date gating, with abstention precision tracked so coverage loss is visible. Numbers invented; precedence-before-generation is the lesson.

## Alternates

- **Let the LLM judge conflicts in the prompt.** Low-stakes internal search with tolerant users; loses auditability and consistency — precedence becomes sampling-dependent and untestable, so keep policy in code and let the model explain the outcome.

- **Single authoritative corpus only (drop tickets).** Policies/manuals fully cover the domain; loses the long tail of real resolutions and error-code fixes that tickets carry — tier and label tickets instead of deleting them.

## Traps

- Ranking purely by similarity, so a stale ticket outranks the current policy and gets cited.

- Post-filtering ACLs after top-k: recall collapse for restricted users plus count/snippet leakage.

- Abstention wording that confirms restricted documents exist ('you lack access to the policy that says...').

- Citation presence treated as support; unverifiable citations shipped.

- Effective dates stored as metadata but never enforced in ranking or generation.

## Follow-ups

**1. Restricted users get 'I don't know' while admins get perfect answers. Debug it.**

Post-filter recall collapse and/or low ACL selectivity breaking in-index ANN traversal; slice Recall@k by selectivity band, move filters inside search, oversample with fixed budgets, materialize authorized IDs for restricted users.

**2. A policy updates at 9am; tickets still cite the old rule. How fast is the copilot correct, and how do you prove it?**

Effective-date gating at retrieval, superseded-by links, index/cache invalidation SLO, stale-source citation rate as a release metric, golden conflict cases in eval.

**3. How do you test that restricted documents never leak?**

Parametrized leak suite (restricted doc x unauthorized user x adversarial query), same-query/different-user golden pairs, count/timing side-channel checks, audit-log review, fail-closed on permission-service timeout.

**4. When should it answer with a labelled conflict vs abstain and escalate?**

Stakes and tier: same-tier current-source conflict or high-stakes action (money, safety, compliance) abstains/escalates; low-stakes or tier-resolvable conflict answers with conflict labelled and both sources cited; policy owned by product, measured by abstention precision/coverage.

**5. Where do diversity caps sit relative to ACL filtering and reranking?**

After ACL filtering and fusion, before rerank: diversifying an unauthorized pool wastes slots and leaks counts; reranking before dedupe wastes the cross-encoder on copies.

**6. How do you keep p95 latency bounded with ACL resolution, hybrid fusion and rerank?**

Parallel arms, bounded pools, caps/MMR on fused list, adaptive rerank depth, ACL-scoped caching, latency budget split across stages with per-stage p95 dashboards.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Authority/conflict policy (tiers, effective dates, applicability, abstain/escalate) | 25 |

| ACL-filtered hybrid retrieval, selectivity, revocation, side channels | 20 |

| Ingestion/chunking/metadata/dedupe design | 15 |

| Fusion, diversity selection, rerank placement | 10 |

| Cited-or-abstain generation and citation verification | 10 |

| Eval slicing, leak/boundary tests, ops, deployment | 20 |

## Closing

The core insight is that relevance is not authority. Hybrid BM25-plus-dense retrieval with RRF and reranking finds candidates — exact error codes lexically, paraphrases semantically — but a designed policy layer decides what may be answered: source trust tiers, product and region applicability, effective-date and superseded-by precedence enforced before generation, not left to the prompt. Access control is inside both search arms before ranking, selectivity-aware, re-verified before generation, with leak suites and same-query different-user tests proving restricted documents never surface, including through counts or abstention wording. Generation is cited-or-abstain, with citations verified in code and material conflicts escalated with evidence. Evaluation slices by query class, source type and ACL band, because aggregate quality hides exactly the failures this system must not have.

## Sources

- Practice-style question built from the advanced RAG hybrid-search sweep: Sujan Kumar Reddy Vuyyuru seed, 2026-12-27 (enterprise support manuals/tickets/policies), ACL/abstention creator posts (claims author-claimed/unverified). No company attribution. — https://lnkd.in/p/duFyEhSJ

- Cormack, Clarke & Büttcher, Reciprocal Rank Fusion, SIGIR 2009 — https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf

- Bruch, Gai & Ingber, An Analysis of Fusion Functions for Hybrid Retrieval, ACM TOIS 2023 — https://ar5iv.labs.arxiv.org/html/2210.11934

- Patel et al., ACORN filtered ANN — https://arxiv.org/html/2403.04871v1
