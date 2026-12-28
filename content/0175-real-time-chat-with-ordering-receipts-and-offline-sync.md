---
title: Real-time chat with ordering, receipts and offline sync
group: System Design
order: 175
---
# Real-time chat with ordering, receipts and offline sync

> Category: Real-time / messaging · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a real-time chat application (WhatsApp/Slack style) with message ordering, delivery receipts, and offline sync.

## Angle

Chat family in syllabus; no chat title in existing bank.

## Model solution — key points

- Diagram: Clients <-> WebSocket gateway tier (connection registry) -> chat service -> message store (partitioned by conversation) + inbox/offline queue -> push (FCM/APNS) for offline; media -> object storage + CDN; presence service (ephemeral).
- Ordering per conversation via server-assigned sequence (or hybrid logical clock), client-generated message IDs for dedupe on retry.
- Delivery semantics: sent (server ack) -> delivered (device ack) -> read (explicit), stored as per-recipient state, not message mutation storms.
- Offline sync: per-device cursor/last-seen sequence, delta fetch on reconnect, gap detection.
- Connection tier stateless-ish: registry maps user->gateway node in Redis, fanout via pub/sub; group chat fanout-on-write vs read by group size.
- Scaling: Connections dominate: millions of mostly-idle WebSockets need gateway tier with heartbeat tuning; message writes partition by conversation ID, hot groups get dedicated handling; media never transits chat service.
- AWS/GCP/Azure: AWS: ALB + ECS/EKS WebSocket gateways + ElastiCache (registry/presence) + DynamoDB/Cassandra-style store + S3/CloudFront + SNS. GCP: GKE + Memorystore + Bigtable/Firestore + Cloud Storage/CDN + FCM. Azure: AKS + Azure Cache + Cosmos DB + Blob/Front Door + Notification Hubs.

## Worked example

100M messages/day ~1.2k/s avg but 100M concurrent connections is the real scale problem — size gateway memory/file descriptors, not just message TPS.

## Alternates — when each wins

- **MQTT-based transport** — Mobile battery/poor networks, QoS levels; more broker ops.
- **Polling/long-polling** — Small scale or restrictive networks; latency/battery trade-off.

## Common traps

- Global total ordering across all conversations — unnecessary and unscalable.
- Polling instead of push for online users.
- Storing presence durably / writing last-seen per heartbeat to DB.
- No dedupe: retry after ack loss duplicates messages.

## Follow-ups

- **End-to-end encryption?** — Server stores ciphertext, key exchange/device keys, receipts/metadata still visible — state limits.
- **Huge group (100k members)?** — Fanout-on-read, slow-mode, read receipts aggregated/sampled.
- **Message edit/delete?** — Tombstone events in sequence, client applies in order, retention policy.
- **Multi-device sync?** — Per-device cursors, own-message echo to other devices.
- **Abuse/spam?** — Rate limits, block/report, metadata-based detection if E2EE.
- **Search history?** — Separate index pipeline, permission-filtered, eventual.

## Closing (60–90 seconds)

Per-conversation sequence, idempotent sends, cursor-based offline sync and a dedicated connection tier — receipts are state, not afterthoughts.

## Source

Paraphrased from: Shalini Goyal (slug goyalshalini, LinkedIn post) — [source post](https://www.linkedin.com/posts/goyalshalini_top-10-system-design-architectures-you-must-activity-7419264925996392448--Vkd)
