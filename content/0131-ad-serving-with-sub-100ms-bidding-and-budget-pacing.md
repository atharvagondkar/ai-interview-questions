---
title: Ad serving with sub-100ms bidding and budget pacing
group: System Design
order: 131
---
# Ad serving with sub-100ms bidding and budget pacing

> Category: Ads / real-time · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design an ad-serving system with sub-100ms bidding and budget pacing at scale.

## Angle

No ads title in existing bank.

## Model solution — key points

- Diagram: Publisher SDK -> ad gateway (deadline budget) -> candidate retrieval (targeting index in memory) -> ranking/bidding (predicted CTR/CVR x bid) -> auction -> creative response; pacing service (budget spend rate) feeds eligibility; impression/click events -> stream -> billing/reporting async.
- Deadline engineering: total <100ms, per-stage budgets, timeouts return house/default ad rather than miss slot.
- Candidate generation from in-memory inverted indexes (geo/device/audience), precomputed eligibility; ranking model inference in-process/nearby.
- Budget pacing: token-bucket/probabilistic throttling per campaign so budget lasts the day, feedback from spend stream with lag compensation.
- Billing correctness async: impression logging deduplicated, invalid-traffic filtering before charging, reconciliation reports.
- Scaling: QPS huge and latency tiny: regional serving, everything hot in memory, models/indexes shipped to serving tier; scale by adding stateless-ish nodes with replicated indexes.
- AWS/GCP/Azure: AWS: ALB + EC2/ECS (in-memory indexes) + ElastiCache + Kinesis + DynamoDB/Aurora for campaigns. GCP: GKE + Memorystore + Pub/Sub/Dataflow + Bigtable. Azure: AKS + Azure Cache + Event Hubs + Cosmos DB. Bare-metal/edge where latency demands.

## Worked example

100ms budget example: network 30ms, retrieval 10ms, ranking 20ms, auction/response 10ms, buffer 30ms — every DB call in path must justify itself.

## Alternates — when each wins

- **Header bidding / external auctions** — Publisher-side competition; latency and fairness complexity.
- **Contextual-only serving** — Privacy-first; simpler targeting, lower yield.

## Common traps

- DB query per ad request in hot path.
- Spending whole daily budget in first hour (no pacing).
- Charging on raw clicks without dedupe/IVT filtering.
- Ranking by bid alone ignoring predicted CTR/quality.

## Follow-ups

- **Cold-start campaign?** — Exploration budget, priors by category, pacing ramp.
- **Frequency capping across devices?** — Identity graph + approximate counters, privacy limits.
- **Model update rollout?** — Shadow scoring, canary regions, instant rollback.
- **Fraud click farm?** — IVT signals, delayed billing, advertiser credits.
- **Privacy/consent (GDPR/ATT)?** — Consent-gated targeting, contextual fallback.
- **Multi-format creatives?** — Pre-rendered variants, size/format eligibility in retrieval.

## Closing (60–90 seconds)

Deadline-budgeted in-memory retrieval+ranking wins the slot; pacing and async billing keep money correct.

## Source

Paraphrased from: Aryan Raskar (LinkedIn post) — [source post](https://www.linkedin.com/posts/aryan-raskar-077640253_25-most-asked-system-design-interview-questions-activity-7513448418468507648-P4zz)
