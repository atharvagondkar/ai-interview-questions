---
title: URL shortener at 100M writes/day with p99 redirects under 50ms
group: System Design
order: 186
---
# URL shortener at 100M writes/day with p99 redirects under 50ms

> Category: Storage / read-heavy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a URL shortener that handles 100M writes/day, guarantees no collisions, supports custom aliases and expiry, and serves redirects at p99 < 50ms globally.

## Angle

Distinct from existing bank (no URL-shortener title); numbers are the post's, solution original.

## Model solution — key points

- Diagram: Client -> CDN/edge redirect cache -> API gateway -> shortener service -> ID allocator (range leases) -> KV store (short_code -> long_url, owner, expiry); analytics events -> queue -> stream aggregator -> warehouse.
- Clarify read:write ratio, alias rules, expiry, analytics, abuse/spam, 301 vs 302 (302 keeps analytics/control, 301 caches at browser).
- No collisions by construction: lease ID ranges to app servers, Base62-encode; custom aliases are a separate namespace with conditional put (fail if exists).
- Redirect path is read-optimised: edge cache hot codes, Redis cache-aside, KV lookup by key; negative-cache unknown codes briefly.
- Expiry/abuse: TTL field checked on read + async sweeper; blocklist check on create and redirect; rate-limit creates per account/IP.
- Scaling: 100M writes/day ~1.2k/s avg, ~5k/s peak — trivial writes; reads dominate (assume 100:1) so scale reads with CDN+cache+KV replicas, shard KV by short_code hash; ID ranges avoid a central counter bottleneck.
- AWS/GCP/Azure: AWS: CloudFront + API Gateway/Lambda or ECS + DynamoDB + ElastiCache + SQS/Kinesis. GCP: Cloud CDN + Cloud Run + Firestore/Bigtable + Memorystore + Pub/Sub. Azure: Front Door + Container Apps + Cosmos DB + Azure Cache for Redis + Service Bus. Pick one primary; multi-cloud only for edge.

## Worked example

7-char Base62 = 62^7 ~3.5 trillion codes; at 100M/day that is ~96 years of IDs. Range lease of 10k IDs/server amortises allocator calls to ~0.1/s.

## Alternates — when each wins

- **Hash + collision retry** — When codes need not be sequential and write volume is low; simpler, but guarantee becomes probabilistic + retry.
- **Snowflake-style IDs** — When multi-region creation without central allocator matters more than short codes.

## Common traps

- Hashing the long URL and hoping collisions are rare — interviewer asked guarantee.
- 301 redirects then promising click analytics you can no longer see.
- Single Redis INCR as global bottleneck/SPOF without range leasing or failover story.
- Ignoring custom-alias squatting, spam links and expiry semantics.

## Follow-ups

- **How do you guarantee uniqueness across regions?** — Regional ID namespaces/prefixes or range leases from a strongly consistent allocator; aliases need conditional writes in home region.
- **A code goes viral — hot key?** — Edge caching, cache replication/request coalescing, 302 with short cache TTL; KV partition is read-scaled.
- **Delete/expiry must take effect immediately?** — Short edge TTL + purge API + tombstone checked on origin; trade p99 vs revocation latency explicitly.
- **Analytics without slowing redirects?** — Fire-and-forget event to queue, aggregate async; sample if volume explodes.
- **Estimate storage for 5 years?** — 100M/day x 365 x 5 ~182B rows x ~200B ~36TB before replication/indexes — state assumptions.
- **Prevent enumeration of sequential codes?** — Randomised/permuted ID encoding or longer codes for private links; rate-limit probing.

## Closing (60–90 seconds)

So: uniqueness by construction, reads served from edge/cache/KV, and the hard parts are alias contention, abuse and revocation — not the redirect itself.

## Source

Paraphrased from: Anurag Rana (LinkedIn post) — [source post](https://www.linkedin.com/posts/anuragrana3_systemdesign-interviewprep-softwareengineering-activity-7495026412551221249-UvWE)
