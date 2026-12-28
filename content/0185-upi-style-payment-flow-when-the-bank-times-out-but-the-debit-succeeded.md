---
title: UPI-style payment flow when the bank times out but the debit succeeded
group: System Design
order: 185
---
# UPI-style payment flow when the bank times out but the debit succeeded

> Category: Payments / ledger · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a UPI-style payment flow covering transaction state modeling, idempotency on retries, double-entry ledgers, and end-of-day reconciliation when the bank's response times out but the debit succeeded.

## Angle

India-specific variant; existing bank has no payments-system-design title.

## Model solution — key points

- Diagram: Payer app -> API gateway -> payment service (state machine + idempotency store) -> ledger DB (double-entry) -> bank/PSP adapter -> NPCI/bank switch; status poller + reconciliation jobs -> exception queue -> ops console; events -> queue -> notifications.
- Model states explicitly: INITIATED -> DEBIT_PENDING -> DEBITED -> CREDIT_PENDING -> SUCCESS/FAILED/UNKNOWN; UNKNOWN is a first-class state, never auto-fail on timeout.
- Idempotency key per payment intent stored with request hash + result; retries return stored outcome, never re-debit.
- Double-entry ledger: every movement is balanced debit/credit entries, append-only, corrections via reversal entries only.
- Timeout-but-debited: query bank status by RRN/reference, hold funds in suspense, auto-reverse or complete once truth known; never guess.
- Scaling: Partition by payer account for ordering per account; ledger writes are the bottleneck — shard by account, keep hot path synchronous only for debit authorisation, async for notifications/recon; peak TPS sizing drives DB/queue capacity.
- AWS/GCP/Azure: AWS: API Gateway + ECS/EKS + Aurora PostgreSQL (ledger) + DynamoDB (idempotency) + SQS/EventBridge + Step Functions. GCP: Apigee/Cloud Run + Cloud SQL/Spanner + Firestore + Pub/Sub + Workflows. Azure: APIM + AKS/Container Apps + Azure SQL/Cosmos + Service Bus + Durable Functions. HSM/KMS per cloud for signing/keys.

## Worked example

Recon example: 10M txns/day, 0.1% UNKNOWN = 10k/day needing status checks; automated polling at 1/5/30 min resolves most, remainder to EOD file recon vs bank statement with suspense ageing report.

## Alternates — when each wins

- **Saga across payer/payee banks** — When you control both sides' services; still needs compensations, not atomicity.
- **Single-ledger wallet model** — When both parties are on your platform — internal transfers can be atomic, external legs still UNKNOWN-prone.

## Common traps

- Treating timeout as failure and refunding while debit stands — double loss.
- Exactly-once claims across bank boundary; honest answer is at-least-once + idempotency + recon.
- Mutable balance column without ledger entries/audit trail.
- No suspense/UNKNOWN handling or customer communication state.

## Follow-ups

- **Duplicate webhook from bank?** — Dedupe on bank reference + state-transition guard (only legal transitions apply).
- **Payer retries with new idempotency key?** — Detect duplicate intent by payer+payee+amount+window, warn/confirm; keys alone cannot stop user double-submit.
- **Ledger DB down mid-payment?** — Fail closed before debit; if after debit, persist intent in WAL/queue and recover state machine on restart.
- **Fraud/velocity checks placement?** — Synchronous risk check pre-debit with tight latency budget, async ML scoring for holds.
- **Reconciliation file disagrees with ledger?** — Exception queue, suspense entries, SLA ageing, manual ops with four-eyes for adjustments.
- **Scale to festival peak 5x?** — Pre-scale adapters, queue non-critical work, per-bank circuit breakers and limits.

## Closing (60–90 seconds)

The design centre is the UNKNOWN state: idempotency prevents our duplicates, the ledger proves what happened, and reconciliation resolves what the bank actually did.

## Source

Paraphrased from: Anurag Rana (LinkedIn post) — [source post](https://www.linkedin.com/posts/anuragrana3_systemdesign-interviewprep-softwareengineering-activity-7495026412551221249-UvWE)
