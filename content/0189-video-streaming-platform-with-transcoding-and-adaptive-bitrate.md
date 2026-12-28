---
title: Video streaming platform with transcoding and adaptive bitrate
group: System Design
order: 189
---
# Video streaming platform with transcoding and adaptive bitrate

> Category: Media / CDN · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a video streaming platform with adaptive bitrate and global CDN strategy (YouTube/Netflix style).

## Angle

Video family in syllabus; distinct bank title.

## Model solution — key points

- Diagram: Upload (resumable, chunked) -> object storage (raw) -> transcoding pipeline (split into chunks, parallel encode ladder) -> packaged segments (HLS/DASH) -> origin -> CDN edge -> player (ABR); metadata/catalog DB, view-count pipeline async.
- Chunked parallel transcoding: split video, encode segments/resolutions in parallel, stitch manifests — long video ready in minutes not hours.
- ABR ladder + segment duration trade-off (startup latency vs switching smoothness), player buffer-based adaptation.
- CDN is the scale story: cache segments at edge, origin shield, popular-content pre-positioning; long-tail from origin.
- Upload resumability, dedupe/copyright fingerprint check async, thumbnail/storyboard generation in pipeline.
- Scaling: Reads (streaming egress) dwarf writes; cost = CDN egress + transcoding minutes — encode popular resolutions first, lazy-encode rare ladder rungs, tier storage raw vs renditions.
- AWS/GCP/Azure: AWS: S3 + MediaConvert/ECS transcoders + CloudFront + DynamoDB/Aurora + SQS. GCP: Cloud Storage + Transcoder API/GKE + Cloud CDN + Cloud SQL/Bigtable + Pub/Sub. Azure: Blob Storage + Media Services/Container Apps + Front Door CDN + Cosmos DB + Service Bus.

## Worked example

1-hour 1080p upload ~ several GB raw; ladder 144p–4K multiplies storage ~2–3x source; CDN hit ratio >95% for popular content is what makes egress affordable.

## Alternates — when each wins

- **Managed transcoding/CDN buy** — Most teams; own catalog/player/analytics, rent encode+edge.
- **P2P-assisted delivery** — Huge live events; complexity/legal/quality risks.

## Common traps

- Streaming from origin/app servers instead of CDN segments.
- Single-resolution encode then wondering about mobile data/buffering.
- Synchronous transcoding blocking upload response.
- No resumable upload for large files on flaky networks.

## Follow-ups

- **Live streaming variant?** — Ingest RTMP/WebRTC, low-latency HLS, segment window, DVR — different latency budget.
- **DRM/geo-restrictions?** — License server, signed URLs, edge geo rules.
- **View counts/recommendations?** — Async event pipeline, approximate counts, separate ranking system.
- **Viral video origin meltdown?** — Request coalescing, origin shield, pre-warm edge.
- **Cost cut 30%?** — Lazy ladder, AV1 for popular, storage tiering, CDN commit pricing.
- **Copyright takedown?** — Fingerprint match, manifest purge + CDN invalidation, appeal flow.

## Closing (60–90 seconds)

Parallel chunk transcoding creates the ladder, CDN segments carry the scale, and ABR hides network variance from viewers.

## Source

Paraphrased from: Abhishek Mogha (LinkedIn post) — [source post](https://www.linkedin.com/posts/abhishek-mogha996899_25-most-asked-system-design-interview-questions-activity-7427575739950059520-ujfk)
