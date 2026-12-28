---
title: Flash-sale inventory: 1M concurrent users, 10K units, no overselling
group: System Design
order: 152
---
# Flash-sale inventory: 1M concurrent users, 10K units, no overselling

> Category: Commerce / inventory · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a flash-sale inventory system for a Big Billion Day style sale: 1M concurrent users on 10K units, no overselling, fair queuing, and graceful degradation when the DB is the bottleneck.

## Angle

Booking/inventory family exists in syllabus, not as an interview-bank title.

## Model solution — key points

- Diagram: CDN static sale page -> virtual waiting room (queue token) -> gateway rate limiter -> inventory service (atomic decrement in Redis/DB) -> reservation with TTL -> order/payment -> queue -> fulfilment; sold-out state pushed via CDN/SSE.
- Separate browsing (CDN-cached, stale counts OK) from claiming (strongly consistent atomic decrement — the only place correctness lives).
- Fair queuing: waiting-room tokens issued in order/randomised batches, bot checks, per-user claim limit.
- Reservation TTL (e.g. 5 min to pay) with release back to pool; payment success converts reservation to order idempotently.
- Graceful degradation: shed browsing/analytics first, protect claim path, show honest sold-out/queue position.
- Scaling: 1M concurrent is mostly reads/queue polls — CDN + token polling with jitter; claim path only needs to process ~10K successes + rejects, so a single atomic counter per SKU (sharded by SKU) suffices; pre-warm caches, load-test the claim endpoint.
- AWS/GCP/Azure: AWS: CloudFront + WAF + API Gateway + ElastiCache Redis (atomic Lua) + DynamoDB/Aurora + SQS. GCP: Cloud CDN + Cloud Armor + Memorystore + Firestore/Spanner + Pub/Sub. Azure: Front Door + WAF + Azure Cache for Redis + Cosmos DB + Service Bus.

## Worked example

10K units, 1M claimants: if claim endpoint admits 5k/s, queue drains in 200s; 99% get sold-out — communicate early via queue position estimate instead of letting all hit inventory.

## Alternates — when each wins

- **DB-only conditional update** — When claim volume is modest; simpler correctness, DB becomes bottleneck sooner.
- **Lottery/raffle model** — When fairness/regulation matters more than speed of sell-out.

## Common traps

- Read-check-write race on stock count in app code.
- Locking the whole catalogue/DB row for the sale.
- No reservation expiry — carts hoard stock forever.
- Letting bots/refresh storms bypass fairness and melt origin.

## Follow-ups

- **Redis counter lost/fails over?** — Persist claims in DB transaction as source of truth or rebuild counter from reservations; fail closed briefly rather than oversell.
- **Payment succeeds after reservation expiry?** — Idempotent order check: if unit re-sold, auto-refund + apology path; extend TTL during payment processing.
- **Multiple SKUs/warehouses?** — Per-SKU counters, warehouse allocation async after claim.
- **Fairness vs revenue (random vs FIFO)?** — State policy choice, randomised batch admission reduces bot timing advantage.
- **Show live stock count?** — Approximate/cached count with 'selling fast' bands; exact count invites gaming and load.
- **Regional sales?** — Pre-allocate inventory quotas per region to avoid cross-region contention.

## Closing (60–90 seconds)

Protect one atomic claim operation, queue everyone else fairly, and let everything else degrade — that is how 10K units survive 1M users without overselling.

## Source

Paraphrased from: Anurag Rana (LinkedIn post) — [source post](https://www.linkedin.com/posts/anuragrana3_systemdesign-interviewprep-softwareengineering-activity-7495026412551221249-UvWE)
