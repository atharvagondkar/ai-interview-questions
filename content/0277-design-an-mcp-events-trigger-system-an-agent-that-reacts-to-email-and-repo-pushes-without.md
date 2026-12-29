---
title: 'Design an MCP Events trigger system: an agent that reacts to email and repo pushes without polling or double-acting'
group: System Design
order: 277
---
# Design an MCP Events trigger system: an agent that reacts to email and repo pushes without polling or double-acting

> Category: MCP Events / trigger systems · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; beta/stable/GA status and roadmap caveats are stated in the solution.

## Prompt

Your agent should draft a reply when an important email arrives and start a code review when a repo push lands, using MCP Events (beta extension; server-initiated push/webhooks are still roadmap work) on top of the stateless 2026-07-28 core — there are no protocol sessions to push down. Design the trigger system end to end: subscription and consent, delivery semantics, dedupe and ordering, replay after disconnect, backpressure when a mailbox or repo goes burst-mode, authorisation at delivery time, and how you guarantee the agent never sends two drafts or reviews the same push twice. State what is beta/roadmap risk and how the design survives the wire format changing.

## Angle

events are at-least-once triggers to re-read state, never truth; exactly-once action comes from idempotent consumers, not the transport

## Model solution — key points

- Start with status honesty: Events is a beta extension (Nov 2026), server-initiated push/webhook standardisation is roadmap priority 1, and the stateless core removed protocol sessions — so you are designing ingress, subscription registry and delivery yourself behind an adapter that isolates beta wire formats from your internal event contract.
- Subscription and consent model: a subscription binds (user, source, filter, action class, scopes, expiry). Consent is per trigger-plus-action, revocable, and re-checked at delivery time because permissions may have been revoked since subscribe; a revoked subscription delivers nothing and is garbage-collected.
- Delivery semantics stated plainly: at-least-once delivery, ordering per aggregate (mailbox thread, repo branch) via partition keys and sequence numbers, never global ordering. Stable event IDs plus a dedupe store keyed by (subscription, event id) with TTL beyond the replay window make redelivery harmless.
- An event is a trigger, not truth: payloads carry IDs and minimal metadata; the agent re-reads current state (the email as it now is, the push head as it now is) before acting, which collapses stale, duplicated and out-of-order events into one correct action and avoids leaking content through the event bus.
- Exactly-once action from idempotent consumers: draft creation and review start carry idempotency keys derived from (subscription, aggregate, state version); the action ledger records intent before execution, so a crash between acting and acknowledging replays into a no-op, not a duplicate.
- Replay and reconnect: consumers ack only after durable enqueue; each subscription has a cursor, gap detection on sequence numbers, and a bounded retention window. Beyond retention, fall back to a state-diff reconciliation scan rather than pretending replay is infinite.
- Backpressure and noise control: per-subscription queues with concurrency caps, coalescing bursty triggers (50 pushes become one review of the latest head), urgency classes with load shedding, dead-letter queues for poison events, and a user-facing noise budget so burst-mode sources digest instead of interrupt.
- Security and beta-risk containment: signed webhooks with replay-window checks, schema registry with versioned contracts, tenant isolation in queues and dedupe stores, and a kill switch per subscription/source. Metrics: delivery lag p95, duplicate rate, replay success, action acceptance, interruptions per accepted action.

## Diagram

```text
Sources -> signed ingress -> durable log (tenant+aggregate partitions)
        |
        v
Subscription registry + delivery-time authorisation
        |
        v
Per-subscription delivery: dedupe, ordering, coalescing
        |
        v
Agent re-reads state -> idempotent action ledger -> audit
```

## Worked example

Hypothetical worked example (illustrative numbers only). 20,000 users, average 3 subscriptions each; email events peak at 400/second, repo pushes at 60/second with CI bursts to 900/second for two minutes. Partitioning by (tenant, aggregate) keeps per-thread ordering; dedupe store holds 7 days of event IDs at roughly 35M rows, trivial for a key-value store with TTL. A mail provider retries a webhook batch three times: dedupe absorbs 2 of 3, the third re-reads thread state, finds the draft already created under the same idempotency key, and no-ops. During the CI burst, coalescing collapses 900 pushes/minute on one repo into a single review trigger for the latest head every 5 minutes, so queue lag stays under 30 seconds and users see one review, not forty. A revoked OAuth grant is caught at delivery-time authorisation: 1,200 queued events for that user are dropped and the subscription deleted, with an audit entry.

## Architecture

Sources (mail, repo) -> signed webhook/event ingress behind API gateway -> schema validation -> durable log/queue partitioned by tenant+aggregate -> subscription registry lookup with delivery-time authorisation -> per-subscription delivery workers (dedupe, ordering, coalescing) -> agent trigger adapter (beta wire format isolated here) -> agent re-reads state via MCP tools -> idempotent action ledger -> draft/review. Side paths: dead-letter queue, replay cursor service, reconciliation scanner, kill switches, metrics/audit pipeline.

## Scaling

Partition by tenant and aggregate for ordering without global locks; hot subscriptions split by sub-key with coalescing absorbing bursts; dedupe and cursor stores are TTL'd key-value workloads; delivery workers scale horizontally per partition; retention window sized to storage budget with reconciliation as the long-tail fallback; slow consumers isolated in their own queues so one stuck agent cannot block fan-out.

## Deployment — AWS / GCP / Azure

- AWS: API Gateway + EventBridge/SQS for ingress and queues, Lambda/ECS delivery workers, DynamoDB for subscriptions/dedupe/cursors, CloudWatch metrics and alarms.
- GCP: API Gateway/Cloud Run ingress, Pub/Sub partitioned topics, Cloud Run workers, Firestore for registry/dedupe, Cloud Monitoring.
- Azure: API Management + Event Grid/Service Bus, Functions/Container Apps workers, Cosmos DB for registry/dedupe, Azure Monitor.

## Alternates

- **Polling with state-diff reconciliation only.** Wins when sources are few, freshness needs are minutes-level, and beta/roadmap risk outweighs latency; loses on cost at scale and on true always-on UX.
- **Long-lived client connection (SSE/websocket) per agent.** Wins for a single-vendor host that stays connected and needs low latency; loses when clients sleep, roam across devices, or the stateless core direction makes sessions your problem anyway.

## Traps

- Promising exactly-once delivery from the transport instead of at-least-once plus idempotent consumers.
- Treating the event payload as truth and acting on stale content instead of re-reading current state.
- Authorising only at subscribe time, so revoked permissions keep receiving events and actions.
- Global ordering requirements that serialise the whole system for no user benefit.
- Building directly on the beta wire format with no adapter, so a spec change becomes a rewrite.

## Follow-ups

**1. The provider sends the same event five times over an hour. What happens?**
Dedupe store absorbs repeats by (subscription, event id); even past dedupe TTL, state re-read plus the action idempotency key make later copies no-ops. Duplicates are a metric, not an incident.

**2. Two pushes land out of order and the older one arrives last. Does the agent review stale code?**
Per-aggregate sequence numbers detect the gap/regression; the trigger re-reads the current head, so the stale event collapses into reviewing latest state or no-ops if already reviewed.

**3. A user revokes access while 1,000 events are queued. Walk the path.**
Delivery-time authorisation fails, queued events for that subscription are dropped, subscription deleted, audit entry written; no action executes on stale consent.

**4. How do you test this before the Events spec stabilises?**
Contract tests against your internal event schema, chaos tests for duplicate/out-of-order/replay, adapter-level conformance tests swapped when the beta changes; feature-flag per source.

**5. Where does the human stay in control?**
Consent per trigger+action, noise budgets and quiet hours, draft-not-send defaults, per-subscription kill switch, and an activity log showing trigger -> action -> attribution.

**6. What breaks first at 100x?**
Hot partitions and dedupe-store write rate; mitigate with sub-key splitting, coalescing, shorter dedupe TTL backed by action-ledger idempotency, and urgency-based shedding.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Delivery semantics: at-least-once, dedupe, per-aggregate ordering | 25 |
| Consent + delivery-time authorisation | 20 |
| Replay, backpressure, coalescing, noise control | 20 |
| Architecture, scaling, AWS/GCP/Azure deployment | 20 |
| Beta/roadmap risk isolation + metrics | 15 |

## Closing

The design rests on one sentence: an event is an at-least-once trigger to re-read state, never the truth itself. Subscriptions carry consent that is re-checked at delivery, ordering is per aggregate rather than global, dedupe and an idempotent action ledger convert duplicate delivery into harmless no-ops, and coalescing plus noise budgets keep burst-mode sources from becoming interruption machines. Because Events is beta and push standardisation is roadmap work, the wire format sits behind an adapter and the internal contract is versioned, so spec change is a contained edit. That combination — honest semantics, state re-read, idempotent action, and beta-risk isolation — is what makes an always-on agent trustworthy enough to act while the user is not watching. Ship it behind per-source flags, measure delivery lag, duplicates, replay success and interruptions per accepted action from day one, and let those numbers — not the beta label — decide when each trigger graduates from draft-only to acting on its own.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Sydney Runkle, LinkedIn post 2026-12-28 (seed: MCP for 2027, Events beta, always-on agents), verified against MCP roadmap and Events extension status (beta, SEP-3415) in the sweep dossier. No company attribution; author claims unverified, roadmap not firm commitments.
- Source: https://lnkd.in/p/dFbmWssC
