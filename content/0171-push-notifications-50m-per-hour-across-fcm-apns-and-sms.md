---
title: Push notifications: 50M per hour across FCM, APNS and SMS
group: System Design
order: 171
---
# Push notifications: 50M per hour across FCM, APNS and SMS

> Category: Notifications / fanout · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a push notification system delivering 50M notifications/hour across FCM, APNS, and SMS: fanout, deduplication, priority tiers, user preferences, and retry-with-backoff on provider failures.

## Angle

Notification family in syllabus; quantified prompt from post.

## Model solution — key points

- Diagram: Producers -> notification API (validate, dedupe key, preferences/consent check) -> priority queues -> channel workers (FCM/APNS/SMS adapters) -> providers; delivery receipts/webhooks -> status store; template service + user/device registry; DLQ + retry scheduler.
- Dedupe on producer-supplied idempotency key + collapse keys per device so retries/updates replace rather than stack.
- Priority tiers with separate queues/worker pools: transactional (OTP) never waits behind marketing; rate-limit per provider/app.
- Preferences/consent/quiet hours checked at send time, not enqueue time; invalid tokens pruned from receipts.
- Retry with exponential backoff + jitter only on transient provider errors; permanent errors to DLQ/status, circuit breaker per provider.
- Scaling: 50M/hr ~14k/s avg, design 3–5x peak; shard queues by priority/channel, workers stateless and autoscaled; SMS is cost/latency bottleneck — fallback channel policy, not default.
- AWS/GCP/Azure: AWS: API Gateway + SQS (priority queues) + ECS/Lambda workers + DynamoDB (devices/status) + SNS/Pinpoint. GCP: Cloud Run + Pub/Sub + Firestore/Bigtable + Firebase Cloud Messaging. Azure: Container Apps + Service Bus + Cosmos DB + Notification Hubs.

## Worked example

OTP tier at 1% of volume = 140/s but p99 <10s SLA; marketing 10M/hr can lag minutes — separate pools make both true.

## Alternates — when each wins

- **Managed push service (SNS/Notification Hubs/FCM direct)** — When volume/team size favours buy; still own dedupe/preferences/priorities.
- **Pull/inbox model** — When delivery guarantee/audit matters more than immediacy; push becomes a wake-up signal.

## Common traps

- One queue for OTP and marketing blasts.
- Retrying permanent failures (bad token) and hammering providers.
- No dedupe — producer retry = user gets five pushes.
- Ignoring provider quotas/feedback (APNS/FCM throttling signals).

## Follow-ups

- **Provider outage?** — Circuit break, queue with TTL per priority, fail over SMS for critical only, status page/comms.
- **Exactly-once delivery?** — Not possible to device; at-least-once + collapse/dedupe + client dedupe by notification ID.
- **Personalisation at fanout?** — Template + variables resolved in worker; precompute segments, avoid per-user DB reads in hot path.
- **Measure delivery/open?** — Receipt ingestion async, aggregate by campaign/channel, privacy-aware retention.
- **Timezone/quiet hours global?** — Store user tz/preferences, schedule with delay queues per region.
- **Abuse/spam producers?** — Per-producer quotas, approval for marketing, complaint feedback loops.

## Closing (60–90 seconds)

Priorities, dedupe and provider feedback loops are the design; raw fanout throughput is the easy part.

## Source

Paraphrased from: Anurag Rana (LinkedIn post) — [source post](https://www.linkedin.com/posts/anuragrana3_systemdesign-interviewprep-softwareengineering-activity-7495026412551221249-UvWE)
