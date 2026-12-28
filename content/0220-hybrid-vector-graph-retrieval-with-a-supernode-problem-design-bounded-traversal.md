---
title: 'Hybrid vector + graph retrieval with a supernode problem: design bounded traversal'
group: System Design
order: 220
---
# Hybrid vector + graph retrieval with a supernode problem: design bounded traversal

> Category: GraphRAG / system design · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design retrieval that seeds from vector search, traverses a KG for relationship questions, and stays within latency budget when a supernode has millions of edges. Include reranking, context assembly and maintenance trade-offs.

## Angle

Vector-seeded entry, type/direction/hop-bounded traversal, deterministic context assembly. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Router by question shape: single-fact/semantic → vector/hybrid; relationship/multi-hop → graph path; aggregation → SQL. Router eval per slice.
- Entry: hybrid dense+BM25 top-k with ACL pre-filter, entity linking to graph nodes with confidence; low-confidence linking falls back to text retrieval.
- Traversal bounds: relationship-type allowlist per intent, direction, max hops (2-3), per-node fan-out cap, supernode handling via intermediate nodes/type specificity/time windows/precomputed aggregates.
- Scoring: path relevance, edge provenance/confidence, recency/validity, source authority; rerank candidate facts/passages together, dedupe, cap context by token budget with trust labels.
- Context assembly deterministic and versioned: facts with citations/traversed subgraph, ordering, conflict flags; unsupported-answer block when evidence weak.
- Scale/failure: graph shard/partition strategy, hot adjacency cache, traversal timeout with partial-result degradation, index freshness/revocation propagation to graph+vector+cache.
- Observability: per-stage latency/recall, traversal fan-out histograms, supernode hit rate, answer faithfulness, cost/query by route.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: GraphRAG / system design
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 'which orders does supplier X delay hit?' Vector seeds supplier node; traversal supplier→component→PO→order bounded to 3 hops, edge types SUPPLIES/USED_IN/ORDERED, fan-out cap 500/node with time filter last 90 days. A country supernode with 4M edges is never expanded raw — intermediate region/plant nodes and type+time bounds keep p95 traversal at 180ms; timeout returns vector-only answer labelled partial.

The quantitative spine to state out loud is:

$$\text{overspend bound}\le\sum_{\text{in-flight}}(\text{reserved}-\text{actual})^{+}\quad\text{with fail-closed admission}$$

Because output tokens are unknown at admission, enforcement is reservation plus settlement; the design goal is a bounded, auditable overspend window, not exact pre-pricing. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Architecture

Query → router → hybrid retrieval + entity linking → bounded graph traversal → reranker → context assembly → LLM with citations; offline: extraction/entity-resolution/validation pipeline feeding graph+vector indexes with ACL/revocation propagation.

## Scaling

Scale stateless tier horizontally; partition by tenant/key with hot-partition mitigation; cache hot reads with ACL-aware keys; queue/backpressure async work; multi-AZ failover with stated RTO/RPO; load-test traversal/routing p95/p99 and cost per request before launch.

## Deployment — AWS / GCP / Azure

['AWS: API Gateway/ALB, ECS/EKS or Lambda, RDS/Aurora or DynamoDB as data model dictates, ElastiCache, SQS/EventBridge, KMS, CloudWatch/X-Ray.', 'GCP: Cloud Load Balancing/API Gateway, Cloud Run/GKE, Cloud SQL/Spanner or Firestore, Memorystore, Pub/Sub, Cloud KMS, Cloud Monitoring/Trace.', 'Azure: API Management/Front Door, Container Apps/AKS, Azure SQL/Cosmos DB, Azure Cache for Redis, Service Bus/Event Grid, Key Vault, Azure Monitor.', 'All clouds: IaC, staged canary + rollback, secrets in KMS/Key Vault, audit logs exported to customer SIEM, cost alerts by tenant/feature.']

## Alternates

- {'title': 'Pure GraphRAG community summaries', 'when': 'Global synthesis questions; loses single-fact precision and costs more to index.'}
- {'title': 'SQL recursive CTEs only', 'when': 'Moderate depth, structured data, existing warehouse — avoid graph infra until traversal patterns prove it.'}

## Traps

- Unbounded BFS from a supernode.
- ACL filtering after traversal/context assembly.
- Graph facts into context without provenance/conflict handling.
- Router with no per-slice eval — graph route silently worse.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on vector-seeded entry, type/direction/hop-bounded traversal, deterministic context assembly. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Router by question shape: single-fact/semantic → vector/hybrid; relationship/multi-hop → graph path; aggregation → SQL. Router eval per slice.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Entry: hybrid dense+BM25 top-k with ACL pre-filter, entity linking to graph nodes with confidence; low-confidence linking falls back to text retrieval. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Scale/failure: graph shard/partition strategy, hot adjacency cache, traversal timeout with partial-result degradation, index freshness/revocation propagation to graph+vector+cache.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Traversal bounds: relationship-type allowlist per intent, direction, max hops (2-3), per-node fan-out cap, supernode handling via intermediate nodes/type specificity/time windows/precomputed aggregates. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Scoring: path relevance, edge provenance/confidence, recency/validity, source authority; rerank candidate facts/passages together, dedupe, cap context by token budget with trust labels.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around vector-seeded entry, type/direction/hop-bounded traversal, deterministic context assembly: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Bound every expansion by type, direction, hops and fan-out, assemble context deterministically with provenance, and degrade to vector-only rather than timing out.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Pascal Delonglee — vector vs GraphRAG trade-off posts (practice-style, study-derived) — https://www.linkedin.com/posts/pascal-delonglee_aiarchitecture-graphrag-vectordatabase-activity-7505877082162364416-mpb1
