---
title: 'Partner agent says ''payment completed'' over A2A: what do you verify before showing success?'
group: Forward Deployed PM
order: 226
---
# Partner agent says 'payment completed' over A2A: what do you verify before showing success?

> Category: A2A trust / fintech UX · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent delegates a money transfer to another company's agent over A2A and receives 'payment completed'. What do you verify against your own records, what UX do you show while pending, and what evidence do you retain?

## Angle

Peer claim vs own system of record; pending-verification UX. Strong answers scope a wedge that ships inside the customer's constraints, name the stakeholder decision that unblocks it, and convert deployment learning into product evidence. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Core principle: A2A answer is a message/claim, not proof — especially cross-company. Success state comes from your ledger/bank/payment rail confirmation, not peer assertion.
- Verify: transaction ID existence in own records, amount/currency/recipient match to authorised mandate, settlement status vs initiated, idempotency key, timestamp, duplicate/replay check.
- Authorisation layer separate: mandate/limit/approver who authorised spend, scoped credential used, policy checks passed — retained for disputes/audit.
- UX states: initiated → pending verification (with expected time, reference ID) → confirmed/failed/needs-review; never show success on peer claim alone; proactive notification on resolution.
- Timeout/escalation: verification SLA, polling/webhook from rail, manual ops queue with evidence pack, customer comms templates for delay vs failure vs duplicate.
- Reconciliation: daily ledger vs peer/rail reports, break investigation, compensation/reversal path — cancelling A2A task does not reverse money movement.
- Trust tiers by partner: signed cards/registry, trial limits, reputation, contract liability, fast revoke/kill switch; limits grow with verified history.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: A2A trust / fintech UX
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: peer returns completed with ref P-991 at T+2s; own ledger shows debit initiated, rail confirmation pending. UI shows 'Payment sent — confirming with bank, ref P-991' not success. At T+40s rail confirms amount/recipient match → success + receipt. If amount mismatches by ₹1, state goes needs-review, funds held per policy, ops gets mandate+claim+ledger evidence pack; user never told success then reversed silently.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Trust peer claim for low-value internal agents', 'when': 'Same company, same ledger, reversible actions — verification can be async sampling.'}
- {'title': 'Block UX until settlement', 'when': 'High-value/irreversible where pending state creates more harm than waiting.'}

## Traps

- Showing success on peer assertion.
- No mandate/evidence retention for disputes.
- Pending state with no reference ID or expected resolution.
- Assuming task cancellation reverses payment.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on peer claim vs own system of record; pending-verification UX. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Core principle: A2A answer is a message/claim, not proof — especially cross-company. Success state comes from your ledger/bank/payment rail confirmation, not peer assertion.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Verify: transaction ID existence in own records, amount/currency/recipient match to authorised mandate, settlement status vs initiated, idempotency key, timestamp, duplicate/replay check. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Reconciliation: daily ledger vs peer/rail reports, break investigation, compensation/reversal path — cancelling A2A task does not reverse money movement.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Authorisation layer separate: mandate/limit/approver who authorised spend, scoped credential used, policy checks passed — retained for disputes/audit. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. UX states: initiated → pending verification (with expected time, reference ID) → confirmed/failed/needs-review; never show success on peer claim alone; proactive notification on resolution.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around peer claim vs own system of record; pending-verification UX: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Treat every peer answer as a claim to reconcile against your own records, design the pending state honestly, and retain mandate-plus-ledger evidence for every rupee.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Sreevani Pedaballi MCP/A2A seed + Brad Wolfe trust-but-verify comment (parent-supplied; practice-style) — https://lnkd.in/p/db6WSfsR
