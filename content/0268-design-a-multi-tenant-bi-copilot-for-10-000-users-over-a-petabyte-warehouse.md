---
title: 'Design a multi-tenant BI copilot for 10,000 users over a petabyte warehouse'
group: System Design
order: 268
---
# Design a multi-tenant BI copilot for 10,000 users over a petabyte warehouse

> Category: System design / multi-tenant analytics platform · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; worked numbers are hypothetical and labelled as such.

## Prompt

Design a multi-tenant BI copilot for 10,000 business users across many customer organisations, over petabyte-scale warehouse data. Requirements: p95 answer in seconds for common questions, strict row-level security and tenant isolation, per-tenant query-cost quotas, freshness from minutes to a day depending on dataset, evidence-bearing reproducible answers, and protection against vague questions scanning the warehouse. Cover ingestion, semantic serving, agent plane, caching, cost control, failure modes and cloud deployment.

## Angle

isolation and cost seams first; the agent is the smallest plane

## Model solution — key points

- Clarify scale and tiers: 10,000 users, peak concurrency Monday-morning shaped, tenant count and isolation tiers (shared warehouse with row-level security, per-tenant schemas, customer-cloud for regulated). Petabyte storage does not mean petabyte scans: serving design ensures common questions never touch raw scale.
- Ingestion and storage: batch, CDC and streaming matched to per-dataset freshness SLAs into warehouse/lakehouse with modelled, owned tables, data contracts and quality gates. Freshness and completeness measured per dataset; metrics inherit weakest input; late data and restatements create vintages.
- Semantic layer per tenant: governed metric definitions, dimensions, synonyms, access rules, versions and owners as tenant-scoped artefacts over shared compiler machinery. Structured metric queries compile deterministically with enforced access predicates; free-form SQL is a labelled, budgeted fallback.
- Agent plane: server-resolved tenant identity and access scope (never from model or browser), planner, schema linking over the catalogue, validation (read-only, allowlists, limits, timeouts, dry-run cost), bounded repair loops that cannot change meaning, deterministic stats and chart tools, step and bytes budgets per question.
- Serving plane: freshness-aware routing across tenant-safe result cache, pre-aggregations at common grains, materialised certified metrics and warehouse long tail. Cache keys include tenant, access scope, definition version, filters, window, grain and freshness epoch; validity gates check additivity and grain before rollup use.
- Cost and concurrency governance: dry-run scan estimates, per-question/tenant/team bytes budgets, confirmation UX for expensive questions, separate concurrency pools for certified versus exploratory traffic, queueing with progressive status, cost attribution per tenant for pricing.
- Evidence, audit and reproducibility: every answer records question, scope, definition versions, compiled query, as-of, vintage, cost and claim classification; logs, traces and eval sets tenant-partitioned like data; leakage canaries ask identical questions across tenants continuously.
- Failure modes and degradation: stale or partial data warn/degrade/refuse by tier; definition publish invalidates cache and replays golden sets; warehouse or model outage degrades to certified cached answers with labelling; schema drift alerts owners before users notice.

## Diagram

```text
Auth -> server-resolved tenant + access scope
        |
        v
Ingestion (batch/CDC/stream) -> modelled tables + contracts
        |
        v
Per-tenant semantic layer (definitions, versions, owners)
        |
        v
Agent: plan, link, compile, validate, budget
        |
        v
Router: cache / pre-agg / materialised / warehouse + quotas
        |
        v
Evidence + audit + leakage canaries + cost attribution
```

## Worked example

Hypothetical sizing (illustrative numbers only). 10,000 users, peak 40 questions/second (hypothetical). Routing mix: 40% result cache, 35% pre-aggregations, 17% materialised metrics, 8% warehouse scans averaging 2 GB after partition pruning and budgets — warehouse load stays trivial against petabyte storage because serving, not scanning, answers common questions. p95 latency (hypothetical): 1.8 seconds cached/pre-aggregated, 9 seconds warehouse path with progressive status. Per-tenant monthly bytes quotas with soft warnings at 80% prevent one customer's vague exploration from becoming everyone's bill. A definition change invalidates version-keyed cache within one publish cycle; canary questions with known answers verify new-definition behaviour per tenant archetype before rollout completes.

## Alternates

- **Per-tenant warehouse compute isolation.** Stronger noisy-neighbour and cost isolation; higher baseline cost and operational sprawl. Offer as premium/regulated tier.
- **Warehouse-native copilot per cloud.** Inherits native security and semantics; multi-cloud tenants fragment experience and definitions. Viable single-cloud strategy.
- **Precompute everything nightly.** Predictable cost and latency for known questions; kills exploratory and intraday freshness. Hybrid routing beats purity.

## Traps

- Tenant identity from request body or model output.
- Shared cache keyed without tenant, access scope or definition version.
- Petabyte scans from vague questions with no dry-run budget or confirmation.
- Row-level security implemented as prompt instructions or model-written filters.
- Logs and eval sets leaking tenant questions and numbers.
- Freshness quoted from pipeline schedule instead of measured completeness.

## Follow-ups

**1. Guarantee tenant isolation end to end?**
Server-resolved identity, policy before generation, enforced predicates, tenant-safe cache keys, partitioned logs/evals, leakage canaries.

**2. A question would scan 800 TB. What happens?**
Dry-run estimate triggers budget block or confirmation with narrower-scope suggestions; exploratory pool queueing protects certified traffic.

**3. Freshness minutes to a day across datasets?**
Per-metric SLAs, ingestion matched to decision latency, as-of and completeness in answers, tiered warn/degrade/refuse.

**4. Definition changes mid-day?**
Version publish, cache invalidation, golden-set replay, old answers reproducible under prior version, subscriber notices.

**5. Warehouse outage at peak?**
Degrade to labelled certified cache/materialised answers, queue exploratory, communicate freshness state; no silent stale answers.

**6. AWS/GCP/Azure deployment differences?**
AWS: S3/Redshift/Athena, Bedrock, IAM controls. GCP: BigQuery row-level security, Vertex AI, Looker semantics. Azure: Fabric/Synapse, Azure OpenAI, Entra ID. Identity propagation and native security are the per-cloud work; architecture ports.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Scale, tiers and isolation design | 20 |
| Ingestion, freshness and contracts | 15 |
| Semantic layer and agent plane | 20 |
| Serving routing and tenant-safe caching | 20 |
| Cost/concurrency governance | 15 |
| Failure modes, audit and cloud mapping | 10 |

## Closing

The design spends its complexity on isolation, serving and cost, because those are where multi-tenant analytics fails: a shared cache, a model-supplied tenant name, a vague question scanning a petabyte. Governed per-tenant semantics, deterministic compilation with enforced access predicates, freshness-aware routing across cache, rollups, materialised metrics and warehouse, and evidence-bearing reproducible answers make p95-in-seconds compatible with strict security. The chat surface is the last and smallest piece; the platform underneath is the product.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- GyaanSetu AI, date not verified in snippet, intent-to-semantic, server-side access context, row-level security, query budgets, tenant-leak tests — https://www.linkedin.com/posts/gyaansetu-ai_%F0%9D%97%94%F0%9D%97%9C-%F0%9D%97%94%F0%9D%97%BB%F0%9D%97%AE%F0%9D%97%B9%F0%9D%98%86%F0%9D%98%81%F0%9D%97%B6%F0%9D%97%B0%F0%9D%98%80-%F0%9D%97%A5%F0%9D%97%BC%F0%9D%98%84-%F0%9D%97%9F%F0%9D%97%B2%F0%9D%98%83%F0%9D%97%B2%F0%9D%97%B9-activity-7486990139127275520-VF1_ (author claims unverified)
- Anatoliy Ponomarenko, date not verified in snippet, connection, metadata and semantics layers; metadata without semantics gives correct SQL, wrong answer — https://www.linkedin.com/posts/aeponomarenko_a-month-ago-i-said-stop-building-mcp-servers-activity-7450865181871636480-AQZr (author claims unverified)
- Adarsh Goyal, date not verified in snippet, semantic layer as grammar engine; structured JSON in, deterministic SQL out; isolate layers per business unit — https://www.linkedin.com/posts/adarsh-goyal-3a240280_two-big-mistakes-that-data-teams-make-when-activity-7489841655852781568-XbLk (author claims unverified)
- Cube documentation, semantic layer, access policies and pre-aggregations (primary source) — https://docs.cube.dev/docs/introduction
- Snowflake documentation, Cortex Analyst and semantic views (primary source) — https://docs.Snowflake.com/user-guide/snowflake-cortex/cortex-analyst
