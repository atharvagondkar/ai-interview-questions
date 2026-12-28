---
title: Food-delivery order assignment in real time
group: System Design
order: 153
---
# Food-delivery order assignment in real time

> Category: Geo / matching · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a food delivery order-assignment system (Swiggy/Zomato style): matching orders to nearby delivery partners in real time, geospatial indexing, partner state transitions, and rejection/reassignment.

## Angle

Matching family in syllabus; distinct interview title.

## Model solution — key points

- Diagram: Customer/restaurant apps -> order service -> dispatch service (geospatial index of partners, scoring) -> offer push to partner app -> accept/reject -> assignment state machine; partner location stream -> ingestion -> geo index + ETA service; events -> queue -> tracking/notifications.
- Partner state machine: OFFLINE/AVAILABLE/OFFERED/ON_DELIVERY with atomic transitions so a partner cannot be double-assigned.
- Candidate generation by geohash/H3 cells around restaurant, expanding radius; score by ETA, direction, load, acceptance history — not just distance.
- Offer with short expiry (e.g. 15–30s), rejection/timeout triggers reassignment excluding decliners; batch nearby orders when beneficial.
- Location ingestion: frequent GPS pings throttled/adaptive, last-known + staleness in scoring; ETA from routing service cached by cell pair.
- Scaling: City-sharded dispatch (no cross-city matching); geo index in memory/Redis per city; peak dinner rush = pre-positioning incentives + surge/batch radius widening; location writes dominate — sample and aggregate.
- AWS/GCP/Azure: AWS: API Gateway + ECS + ElastiCache (geo) + Aurora/DynamoDB + Kinesis/SQS + SNS. GCP: Cloud Run/GKE + Memorystore + Cloud SQL/Bigtable + Pub/Sub/Dataflow. Azure: Container Apps/AKS + Azure Cache + Cosmos DB + Event Hubs/Service Bus.

## Worked example

Partner ping every 5s x 100k partners = 20k writes/s — too much for primary DB; keep in geo cache/stream, persist downsampled track only.

## Alternates — when each wins

- **Auction/bidding dispatch** — When partners are independent contractors choosing jobs; slower, different incentives.
- **Centralised optimisation (min-cost flow)** — At large scale with batching windows; trades latency for global optimum.

## Common traps

- Nearest partner = best partner (ignores direction, restaurant prep time, batching).
- Assigning before food is ready — partner waits, capacity wasted; time dispatch to prep estimate.
- No atomic claim — two orders offered/accepted by same partner.
- GPS treated as truth despite staleness/spoofing.

## Follow-ups

- **Restaurant delays prep?** — Re-time pickup, allow partner swap before pickup, communicate revised ETA.
- **Partner accepts then goes offline?** — Heartbeat loss -> reassign, order state preserved, partner penalised per policy.
- **Batching two orders?** — Only if drop-offs align and SLA slack exists; show combined route/ETA.
- **Surge pricing/incentives?** — Demand-supply per cell drives customer fee and partner incentive separately.
- **Cold start in new city?** — Wider radius, manual ops dispatch fallback, seed partner supply first.
- **Fairness of earnings?** — Score includes idle time/opportunity balancing, auditable assignment logs.

## Closing (60–90 seconds)

Dispatch is a state machine plus a scoring function over a live geo index — correctness is atomic assignment, quality is ETA-aware scoring and fast reassignment.

## Source

Paraphrased from: Anurag Rana (LinkedIn post) — [source post](https://www.linkedin.com/posts/anuragrana3_systemdesign-interviewprep-softwareengineering-activity-7495026412551221249-UvWE)
