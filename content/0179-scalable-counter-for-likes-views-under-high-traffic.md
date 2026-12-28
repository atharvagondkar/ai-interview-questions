---
title: Scalable counter for likes/views under high traffic
group: System Design
order: 179
---
# Scalable counter for likes/views under high traffic

> Category: Real-time / counting · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

How would you design a scalable counter (like counting likes/views)? Clarify increments per second, real-time accuracy, and whether eventual consistency is acceptable.

## Angle

Worked series question in post; original solution here.

## Model solution — key points

- Diagram: Clients -> API -> counter service -> Redis sharded counters (per entity, N shards) -> async flush/aggregation -> DB (durable total) -> read API (cache + aggregated value); events -> stream for analytics.
- Split accuracy needs: display count can be eventual/approximate; billing/ranking counts need durable event log.
- Sharded counters: increment random shard to avoid hot key, sum on read or maintain rolled-up total async.
- Idempotency per user-action for likes (user already liked = no double count) vs anonymous views (sampling/approx).
- Flush deltas periodically to DB with checkpointing so Redis loss loses at most flush window — state the bound.
- Scaling: Hot entity (viral post) is the bottleneck: shard count grows with traffic, read path caches total with short TTL; write path is O(1) INCR, aggregation is background.
- AWS/GCP/Azure: AWS: API Gateway + ElastiCache Redis cluster + DynamoDB/Aurora + Kinesis/SQS. GCP: Cloud Run + Memorystore + Bigtable/Cloud SQL + Pub/Sub. Azure: Container Apps + Azure Cache for Redis + Cosmos DB + Event Hubs.

## Worked example

1M increments/s on one key serialises; 100 shards -> 10k/s per shard, read sums 100 values or reads pre-aggregated total updated every second.

## Alternates — when each wins

- **Approximate counting (HyperLogLog/count-min)** — For unique viewers at huge scale where exactness is not needed.
- **DB-only counters** — Low traffic; simplest correctness, no cache-loss window.

## Common traps

- Single DB row UPDATE per like — lock contention melts.
- Claiming exact real-time count and infinite scale simultaneously.
- No dedupe for like/unlike toggling.
- Losing counts silently on cache eviction/failover.

## Follow-ups

- **Unlike/decrement?** — Same sharded path with per-user state check; floor at zero via reconciliation.
- **Exact count for creator payout?** — Event log as source of truth, counter is derived; periodic reconciliation.
- **Bot-inflated views?** — Rate limits, dedupe windows, anomaly filtering before counting.
- **Read your own like immediately?** — Client optimistic UI + per-user state read, global count eventual.
- **Multi-region?** — Regional shards summed globally async; display regional+global lag honestly.
- **Counter per entity vs global?** — Shard key design and memory estimate per entity.

## Closing (60–90 seconds)

Shard the hot key, aggregate asynchronously, and be explicit about which counts are exact and which are display-grade.

## Source

Paraphrased from: Kuldeep Tiwari (LinkedIn post) — [source post](https://www.linkedin.com/posts/kuldeep-tiwari-854091255_systemdesign-developerjourney-techinterviews-activity-7444993124214665216-ZTqK)
