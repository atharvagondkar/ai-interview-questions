---
title: 'Human approval in LangGraph: what breaks on resume?'
group: AI Engineering
order: 215
---
# Human approval in LangGraph: what breaks on resume?

> Category: Agents / HITL · Difficulty: hard · Company: — · Status: single report

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Add human-in-the-loop approval to a LangGraph agent that can issue refunds. The graph pauses for approval, sometimes for hours, then resumes. What breaks on resume, and how do you design approval so a stale or double approval cannot double-pay?

## Angle

Interrupt + checkpointer + resume semantics; side effects after interrupt or idempotent. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Design: draft node → interrupt() with approval payload (exact action, amount, recipient, evidence) → checkpointer persists state per thread_id → Command(resume=decision) continues; conditional edge approve/edit/reject.
- Resume gotcha: paused node re-runs from its first line — side effects before interrupt() repeat. Put side effects after interrupt, in a separate execute node, or make them idempotent.
- Approval bound to exact arguments: hash of action+amount+recipient; any edit invalidates approval and re-enters review; approver identity and timestamp in state/audit.
- Staleness: approval TTL, revalidate balance/policy/recipient status on resume; long pauses need timeout/escalation so threads do not pause forever.
- Execute node: idempotency key from business intent (refund_id), atomic operation record, provider dedupe; approval ≠ execution proof — verify provider response.
- Skip HITL for read-only/low-risk; per-tool approve/edit/reject middleware by risk tier; approval rate/edit-rate/time-to-review as product metrics.
- Test: kill process while paused, resume after deploy, double-click approve, approve-then-edit, expired approval — each must yield at most one payment.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / HITL
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: refund ₹12,000 drafted, interrupt pauses. Approver edits amount to ₹9,000 — hash mismatch forces re-approval of ₹9,000 payload. Execute uses idempotency key refund:order_481:v2; a retry after timeout returns original provider result instead of paying again. If approval sits 26h past 24h TTL, resume revalidates and re-queues rather than executing stale intent.

The quantitative spine to state out loud is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'interrupt_before static breakpoint', 'when': 'Simpler graph, good when pause point is fixed; less flexible payload than interrupt() inside node.'}
- {'title': 'External workflow engine (Temporal)', 'when': 'When pauses last days, cross services, or need compensation/saga guarantees beyond graph checkpointing.'}

## Traps

- Side effect before interrupt() — repeats on resume.
- Approval as boolean flag not bound to exact arguments.
- No TTL/revalidation — stale approval executes changed world.
- Prompt wording as HITL instead of graph/state design.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on interrupt + checkpointer + resume semantics; side effects after interrupt or idempotent. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Design: draft node → interrupt() with approval payload (exact action, amount, recipient, evidence) → checkpointer persists state per thread_id → Command(resume=decision) continues; conditional edge approve/edit/reject.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Resume gotcha: paused node re-runs from its first line — side effects before interrupt() repeat. Put side effects after interrupt, in a separate execute node, or make them idempotent. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Skip HITL for read-only/low-risk; per-tool approve/edit/reject middleware by risk tier; approval rate/edit-rate/time-to-review as product metrics.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Approval bound to exact arguments: hash of action+amount+recipient; any edit invalidates approval and re-enters review; approver identity and timestamp in state/audit. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Staleness: approval TTL, revalidate balance/policy/recipient status on resume; long pauses need timeout/escalation so threads do not pause forever.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around interrupt + checkpointer + resume semantics; side effects after interrupt or idempotent: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

In short: pause in state, bind approval to the exact payload, revalidate on resume, and execute idempotently — the resume re-execution gotcha is where naive HITL double-pays.

## Source & status

- Status: single report — author-claimed as asked; not independently verified.
- Source: PRAVEEN RAJA — LangGraph HITL post (single report: author claims it keeps coming up in agentic AI interviews; uncorroborated) — https://www.linkedin.com/posts/praveenrajadev_langgraph-agenticai-humanintheloop-activity-7524703614951698432-Hpn6
