---
title: Design an eval platform for 100 AI features
group: System Design
order: 209
---
# Design an eval platform for 100 AI features

> Category: AI platform / evaluation infrastructure · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your company has 100 AI features across teams — chatbots, RAG search, agents, classifiers, summarisation. Design the shared evaluation platform: how teams register suites, run evals in CI and on schedules, grade with deterministic checks, judges and humans, and how leadership sees quality without each team reinventing tooling.

## Angle

This is a platform design question: multi-tenancy, heterogeneous graders, cost control and governance matter as much as any single metric. Strong answers standardise the plumbing and the evidence format while letting teams own their cases and rubrics.

## Model solution — key points

- **Clarify scale and shape first.** 100 features, assume tens of thousands of eval cases total, PR-triggered runs per team plus nightly full suites, judge calls dominating cost and latency. Features differ wildly — a classifier needs exact-match accuracy, an agent needs sandbox state assertions — so the platform standardises orchestration, storage and reporting, not one metric to rule them all.
- **Core architecture.** A control plane (suite registry, run scheduling, policy/gate configuration, identity and tenancy) and a data/execution plane (stateless eval workers pulling jobs from a queue, grader services, artefact store). Teams declare suites as code in their repos — cases, rubric, graders, bars — and the platform versions them by content digest on every run.
- **Case and dataset management.** Versioned datasets with slice tags (intent, risk, language), held-out slices with restricted access, PII classification and scrubbing on ingestion, and lineage: every case knows whether it came from production failures, labelling or synthesis. Dataset edits are reviewed changes, diffable like code.
- **Grader abstraction.** A common grader interface with three families: deterministic (schema, exact values, state assertions, policy checks), model judges (pinned versions, rubric-as-code, verdict caching keyed by input/output/rubric hash), and human review (queues, assignment, agreement tracking). Graders compose per suite; results record grader identity and version so scores stay comparable.
- **Execution at scale.** Queue-based fan-out with per-tenant quotas and priorities — PR gates preempt nightly backfills — plus result caching so unchanged case/output pairs are never re-judged. Judge calls are batched and rate-limited per provider; cost is metered per team and per run, with budgets and alerts, because unmetered judge spend is how platforms die.
- **Storage and reporting.** Append-only run store: every run records suite digest, system version, per-case verdicts, slice aggregates with confidence intervals, cost and latency. A comparison service does paired baseline-versus-candidate analysis. Dashboards show per-feature quality, worst slices, judge–human agreement and gate/override history — leadership sees trends and exceptions, not 100 raw averages.
- **CI/CD integration as a first-class API.** Required status checks, PR comments with flipped cases, tiered runs (fast slice per PR, full suite pre-release), and gate policies (per-slice bars, tolerance, override workflow with named approver). The platform's job is making the honest path the easy path: templates and golden-path SDKs so a new feature gets evals in an afternoon.
- **Online evaluation alongside offline.** Production trace sampling, shadow scoring of live traffic, human audit queues and drift alerts feed cases back into datasets. The platform closes the loop: production failures become candidate golden cases with privacy review, per team.
- **Multi-tenancy, security and compliance.** Tenant isolation for cases and traces (features may handle regulated data), encryption at rest, audit logs of dataset access and gate overrides, data-residency controls, and secrets management for model providers. Held-out slices get stricter ACLs than development slices.
- **Scaling and failure behaviour.** Workers are stateless and horizontally scaled; the queue absorbs nightly spikes; judge-provider outages degrade to queued retries or deterministic-only tiers with explicit "judge unavailable" status — never silently passing. Backpressure and per-tenant fairness stop one team's mega-suite starving everyone else's PR gates.
- **Cloud mapping.** On AWS: SQS/EventBridge for scheduling and queues, ECS/EKS or Lambda for workers, S3 for artefacts, DynamoDB/RDS for registry and runs, Bedrock or external APIs for judges. On GCP: Pub/Sub, Cloud Run/GKE, GCS, Cloud SQL/Spanner, Vertex AI. On Azure: Service Bus, Container Apps/AKS, Blob Storage, Cosmos DB/SQL, Azure OpenAI. The design is cloud-portable; the managed queue, object store and container platform are the load-bearing choices in each.

## Worked example

Hypothetical worked example (illustrative numbers only): 100 features average 400 cases each; PR-tier runs use a 25% slice, nightly runs the full suite with agent features running 3 trials. Rough load: 300 PR runs/day × 100 cases = 30,000 gradings, plus nightly 40,000 cases × ~1.6 average trials ≈ 64,000 — about 94,000 gradings/day, of which judge-graded share after caching is perhaps 50,000 calls. At a hypothetical ₹4 per judge call that is ₹2 lakh/day uncached, which is why verdict caching, deterministic-first grading and per-team budgets are architecture, not optimisation. A chunking change in one RAG feature triggers its PR slice in 6 minutes, blocks on a policy-slice regression, and leadership's dashboard shows the block, the override rate and judge–human agreement — not just a green average.

## Alternates — when each wins

- **Buy a vendor eval platform** — Wins when speed matters and data-residency/tenancy constraints allow; loses when cases are highly regulated or graders are deeply custom (agent sandboxes).
- **Federated model: shared standards, team-run infra** — Wins in loosely coupled orgs; loses comparability and duplicates cost, so standardise at least the run/evidence format.
- **Central platform team owns suites too** — Wins for a few flagship features; collapses at 100 features because case knowledge lives with feature teams.

## Common traps

- One metric and one dashboard average imposed on heterogeneous features.
- No caching or budgets, so judge costs explode and teams bypass the platform.
- Datasets without versioning, slices or held-out access control.
- PR gates so slow or flaky that overrides become culture.
- Offline-only platform with no production-trace feedback loop.
- Ignoring tenancy, PII and audit needs until compliance blocks launch.

## Follow-ups

- **How do you onboard feature number 101 in an afternoon?** — Pointer: templates per feature archetype, SDK, example suites, golden-path CI wiring; measure time-to-first-gate.
- **A team's suite is flaky and blocks everyone. Platform response?** — Pointer: per-case flip tracking, quarantine workflow with owners, flakiness budget per suite.
- **Judge provider has an outage during release day. Behaviour?** — Pointer: explicit degraded tiers, queued retries, deterministic-only gating with human approval — never silent pass.
- **How do you compare quality across unlike features for leadership?** — Pointer: do not rank raw scores; report bar adherence, worst slices, agreement and trend per feature.
- **Where does human review fit at this scale?** — Pointer: shared queue infrastructure, per-team reviewer pools, agreement tracking, routing by stakes and judge uncertainty.
- **Cost per team doubles in a month. What do you inspect?** — Pointer: cache hit rate, suite growth, trial counts, judge model mix; budgets and alerts should have fired first.

## Closing (60–90 seconds)

"I would build a platform that standardises plumbing and evidence while teams own cases and rubrics. Suites as code, versioned by digest, with stratified datasets and protected held-out slices; a grader abstraction spanning deterministic checks, pinned and cached model judges, and human review; queue-based execution with per-tenant quotas, PR-tier speed and nightly depth; and an append-only run store feeding paired comparisons, per-slice dashboards and gate/override governance. Production traces flow back into datasets so the platform learns from failures. On any cloud — AWS, GCP or Azure — the shape is managed queues, stateless workers, object storage and metered judge calls. The platform succeeds when the honest path is the easiest path for the hundredth team, not just the first."

## Source

Paraphrased from: Kehinde Ogunlowo — LinkedIn — [source post](https://www.linkedin.com/posts/kehinde-ogunlowo_llmops-aievaluation-llmevals-activity-7514634100801015808-TP1-) and Shreyansh Sharma — LinkedIn — [source post](https://www.linkedin.com/posts/sharma-shreyansh_aitesting-agenticai-llmevaluation-activity-7455116523515564032-003D) — practice-style study posts on eval gates and CI pipelines, extended to platform scale; the solution above is original.
