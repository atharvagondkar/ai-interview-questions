---
title: Ride-hailing driver matching with geospatial indexing
group: System Design
order: 177
---
# Ride-hailing driver matching with geospatial indexing

> Category: Geo / matching · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a ride-hailing dispatch system with real-time driver matching and surge pricing.

## Angle

Suresh G. post also traces Uber H3 matching; source here is Raskar list.

## Model solution — key points

- Diagram: Rider/driver apps -> gateway -> trip service (state machine) -> matching service (H3/geohash index of available drivers) -> offer/accept -> trip tracking (location stream) -> pricing service (supply/demand per cell) -> payments/notifications.
- Driver location index: H3 cells, update on movement threshold not every GPS tick; query expanding rings around pickup.
- Matching score: ETA to pickup (road network, not straight line), driver rating/vehicle class, fairness/idle time; atomic driver claim.
- Trip state machine with idempotent transitions: REQUESTED->MATCHED->ARRIVED->ON_TRIP->COMPLETED/CANCELLED, each side's cancel rules.
- Surge: supply/demand ratio per cell/time window, capped, shown upfront and locked at booking; driver incentives separate lever.
- Scaling: City/region sharding; location writes dominate (throttle, in-memory index, downsampled persistence); peak events (stadium exit) = cell hotspots needing queueing and pickup-point guidance.
- AWS/GCP/Azure: AWS: API Gateway + ECS/EKS + ElastiCache + Aurora/DynamoDB + Kinesis + SNS. GCP: GKE/Cloud Run + Memorystore + Cloud SQL/Bigtable + Pub/Sub/Dataflow + FCM. Azure: AKS/Container Apps + Azure Cache + Cosmos DB + Event Hubs + Notification Hubs.

## Worked example

50k drivers pinging every 4s = 12.5k updates/s per city — index in memory, persist trip track only; matching query touches nearby cells, not all drivers.

## Alternates — when each wins

- **Batch matching (min-cost assignment)** — Dense areas, 5–10s windows improve global ETA vs greedy.
- **Driver choice marketplace** — Drivers see destination/fare and pick; acceptance dynamics change.

## Common traps

- Straight-line nearest driver across a river/highway.
- Double-assigning driver without atomic claim/state check.
- Surge computed globally instead of per cell/time.
- Storing every GPS ping in primary DB forever.

## Follow-ups

- **Driver rejects/cancels?** — Rematch excluding driver, protect rider ETA, policy penalties.
- **ETA accuracy?** — Routing engine + traffic, cache cell-pair ETAs, learn from completed trips.
- **Scheduled rides?** — Future matching window, driver commitment incentives.
- **Safety: share trip, SOS?** — Live location sharing link, recording/retention policy, ops escalation.
- **Airport queue fairness?** — FIFO geofenced queue overriding pure ETA score.
- **Multi-stop/pooling?** — Route insertion cost, detour caps — separate optimisation.

## Closing (60–90 seconds)

Geo-index for candidates, ETA-aware scoring, atomic claim, and per-cell surge — with location ingestion engineered as the main write load.

## Source

Paraphrased from: Suresh G. (LinkedIn post; Uber H3 write-up matched to driver matching) — [source post](https://www.linkedin.com/posts/suresh-g-688608191_every-system-design-interview-question-has-activity-7528089502997913600-ULEx)
