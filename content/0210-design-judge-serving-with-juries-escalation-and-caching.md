---
title: Design judge serving with juries, escalation and caching
group: System Design
order: 210
---
# Design judge serving with juries, escalation and caching

> Category: LLM-as-judge infrastructure · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design the serving layer for LLM judges used across many teams: single judges, multi-model juries, cost-tiered escalation to stronger models and humans, and verdict caching — with latency, cost, reliability and auditability requirements.

## Angle

A judge is a production dependency with biases, version drift and a bill. The design must make verdicts reproducible, disagreement useful, and cost proportional to decision stakes — not call the biggest model for every case.

## Model solution — key points

- **Clarify the workload.** Two modes with different shapes: offline batch grading (CI evals, nightly suites — throughput and cost dominate) and online scoring (live traffic sampling, guardrail checks — latency dominates). Assume, hypothetically, tens of thousands of verdicts/day offline and a sampled online stream; design one API serving both with priority classes.
- **API and request model.** A verdict request carries: input, candidate output(s), rubric identifier and version, criterion, stakes class, and idempotency key. The response returns verdict, structured rationale, judge identity/version, confidence signals and cost. Rubrics are versioned artefacts in a registry, never free-text pasted per call, so verdicts are attributable and comparable.
- **Tiered escalation by stakes and uncertainty.** Tier 1: deterministic checks where applicable (free, exact). Tier 2: a small, fast judge for routine cases. Tier 3: a stronger judge when Tier 2 is low-confidence, the case is high-stakes, or the verdict would block a launch. Tier 4: human review queue. Escalation policy is configuration per rubric/stakes class, and every escalation records why.
- **Juries where disagreement is information.** For high-stakes or launch-gating verdicts, run 2–3 judges from different model families in parallel; majority verdict with disagreement routed to humans or the strong tier. Track per-judge agreement with humans and with each other; a jury member drifting from calibrated behaviour gets down-weighted or removed. Juries cost multiples — reserve them for decisions that warrant it.
- **Verdict caching, correctly keyed.** Cache key = hash of (input, output, rubric version, judge model/version, criterion). Identical re-runs in CI then cost nothing and return identical verdicts, which also stabilises gates. Cache invalidation is automatic via version changes in the key; never cache across rubric or judge versions. Store rationale with the verdict for audit.
- **Bias controls in the serving path.** Pairwise requests are order-swapped by the service (both orders judged, consistency required), presentation is blinded (no version labels), and length/metadata artefacts are stripped where they are not part of the criterion. Bias probes — padded/truncated variants — run on a schedule against each judge version.
- **Calibration registry and authority levels.** Each judge/rubric pair carries its calibration record: human-agreement metrics per slice, false-pass rates, calibration date, and authority level (advisory, gating-routine, gating-critical). The serving layer refuses gating use beyond a judge's authority and flags stale calibrations. Version pinning is enforced; provider-side model changes trigger re-calibration workflows.
- **Reliability and backpressure.** Queue-based batch execution with per-tenant quotas and priorities (PR gates ahead of backfills), provider rate-limit management, retries with backoff for transient failures, and circuit breakers per provider. Degraded mode is explicit: verdicts marked unavailable or advisory-only — never fabricated passes when judges are down.
- **Cost and latency accounting.** Every verdict meters tokens, model, latency and cache hit/miss, attributed to team and rubric. Budgets and alerts per tenant; dashboards show cost per verdict by tier and escalation rates. A rising escalation rate signals rubric ambiguity or distribution shift, not just spend.
- **Audit and reproducibility.** Append-only verdict log: request hash, rubric/judge versions, tier path, jury votes, final verdict, timestamps. Any historical score can be explained and, where the judge version still exists, reproduced.
- **Cloud mapping.** AWS: API Gateway + SQS, ECS/EKS workers, ElastiCache/DynamoDB for cache, S3 for verdict artefacts, Bedrock/external judges. GCP: Cloud Run/GKE, Pub/Sub, Memorystore/Firestore, GCS, Vertex AI. Azure: Container Apps/AKS, Service Bus, Azure Cache/Cosmos DB, Blob Storage, Azure OpenAI. The portable core is queue + stateless workers + versioned registry + hash-keyed cache.

## Worked example

Hypothetical worked example (illustrative numbers only): nightly suites request 60,000 verdicts. Deterministic checks settle 15%. Of the rest, cache hits (unchanged cases from previous runs) absorb 45%. Small-judge tier grades most remaining cases at a hypothetical ₹1.5 each; 8% escalate to a strong judge at ₹12; 0.7% reach humans. Blended cost lands near ₹2.2 per verdict instead of ₹12 for strong-judge-everything — roughly a 5× saving — while launch-gating slices always run a three-family jury with order-swapped pairwise checks. When one jury member's human agreement slips from 86% to 76% after a provider update, the registry flags it, its votes are down-weighted, and re-calibration is scheduled before it gates again.

## Alternates — when each wins

- **Single strong judge for everything** — Wins at small scale or when verdict volume is low and simplicity beats cost; loses badly on unit economics and single-family bias at scale.
- **Jury on every verdict** — Wins only for tiny, ultra-high-stakes volumes; elsewhere disagreement routing gives most of the benefit at a fraction of cost.
- **No caching, always fresh judging** — Wins if outputs are never repeated and judge variance itself is being studied; loses reproducibility and pays repeatedly for identical questions.

## Common traps

- Cache keys that omit rubric or judge version, serving stale verdicts as current.
- Escalation by vibes instead of stakes/uncertainty policy with recorded reasons.
- Jury of near-identical models — correlated biases voting together.
- Silent degradation to pass/advisory when providers fail.
- No calibration registry, so any judge gates anything.
- Cost unmetered per tenant until the bill arrives.

## Follow-ups

- **How do you decide escalation thresholds?** — Pointer: from calibration data — confidence bands where false-pass risk exceeds the stakes budget; tune per rubric, review escalation rates.
- **Jury members disagree 30% of the time. Healthy?** — Pointer: check rubric ambiguity and per-judge human agreement; disagreement should route and teach, not just cost.
- **Cache hit rate is near zero. Diagnosis?** — Pointer: outputs churn every run, keys include volatile fields, or suites regenerate cases; fix key design and case stability.
- **Online scoring needs p95 under 300 ms. Design changes?** — Pointer: small judge or distilled classifier inline, async strong-judge audit on samples, precomputed deterministic checks.
- **A judge version is deprecated by the provider. Migration plan?** — Pointer: dual-run old/new on calibration set, compare agreement, cut over with authority re-earned, keep history attributable.
- **How do you prevent rubric sprawl across teams?** — Pointer: registry with shared criterion templates, review for gating rubrics, usage analytics to retire dead rubrics.

## Closing (60–90 seconds)

"I would serve judges as a metered, versioned production dependency. Requests reference versioned rubrics; deterministic checks settle what they can; a small judge handles routine cases; uncertainty or high stakes escalate to a stronger judge, a cross-family jury, or humans — with the reason recorded. Verdicts are cached by input, output, rubric and judge version, so CI re-runs are free and stable, and pairwise judging is order-swapped and blinded inside the service. A calibration registry controls which judges may gate which decisions, and provider outages degrade explicitly, never into silent passes. The result: cost proportional to stakes, disagreement treated as signal, and every verdict reproducible and auditable."

## Source

Paraphrased from: Shubham Darokar — LinkedIn — [source post](https://www.linkedin.com/posts/shubhamdarokar_generativeai-llm-agenticai-activity-7479386814219481089-p5FS) — practice-style study post on trustworthy judge design; the solution above is original.
