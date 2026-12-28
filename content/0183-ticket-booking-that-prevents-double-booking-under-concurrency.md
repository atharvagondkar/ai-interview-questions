---
title: Ticket booking that prevents double-booking under concurrency
group: System Design
order: 183
---
# Ticket booking that prevents double-booking under concurrency

> Category: Commerce / inventory · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a ticket booking system that prevents double-booking under high concurrent demand.

## Angle

Distinct from flash-sale SKU counter: seat-level contention.

## Model solution — key points

- Diagram: CDN event/seat-map reads -> waiting room for hot events -> booking service (seat hold with TTL, atomic compare-and-set per seat) -> payment -> confirm/release; order DB + ledger; notifications async.
- Seat state machine: AVAILABLE->HELD (user, expiry)->BOOKED; transitions are atomic conditional updates, never read-then-write in app.
- Hold TTL aligned to payment window; expiry job + lazy check on read releases seats; payment webhook idempotent.
- Seat-map reads cached with version/ETag, slightly stale OK — claim path is authoritative.
- Fairness/anti-bot: queue tokens for on-sale spike, per-user ticket limits, CAPTCHA/device signals.
- Scaling: Contention is per-event/per-seat, not global: shard by event, hot event gets queue + dedicated capacity; most events are low traffic and share infra.
- AWS/GCP/Azure: AWS: CloudFront + WAF + API Gateway + Aurora/DynamoDB conditional writes + ElastiCache holds + SQS. GCP: Cloud CDN/Armor + Cloud Run + Cloud SQL/Spanner + Memorystore + Pub/Sub. Azure: Front Door/WAF + Container Apps + Azure SQL/Cosmos + Azure Cache + Service Bus.

## Worked example

20k seats, 500k on-sale users: waiting room admits at booking-service safe rate (e.g. 2k/s), seat claims are single-row conditional updates — DB handles it if reads are cached.

## Alternates — when each wins

- **General-admission counter model** — No seat choice — flash-sale counter design suffices.
- **Lottery pre-sale** — Extreme demand fairness; slower, different UX.

## Common traps

- Locking entire event/seat map for each booking.
- Hold without expiry — abandoned carts block sales.
- Trusting cached seat map at claim time.
- Payment success after hold expiry with seat resold and no refund path.

## Follow-ups

- **Group seats together?** — Contiguous-block search, hold block atomically or fail cleanly.
- **Resale/transfer?** — Ownership transfer with fraud checks, original ticket invalidation.
- **Dynamic pricing?** — Price locked at hold time, disclosed; regulatory caps.
- **Venue map changes?** — Versioned seat maps, migrate holds/bookings with comms.
- **Partial payment failure?** — Release or extend hold once, clear user state.
- **Bot onsale attack?** — Queue + identity/payment instrument limits, anomaly detection.

## Closing (60–90 seconds)

Atomic seat holds with TTL are the correctness core; queueing and cached seat maps keep the spike off that core.

## Source

Paraphrased from: Aryan Raskar (LinkedIn post) — [source post](https://www.linkedin.com/posts/aryan-raskar-077640253_25-most-asked-system-design-interview-questions-activity-7513448418468507648-P4zz)
