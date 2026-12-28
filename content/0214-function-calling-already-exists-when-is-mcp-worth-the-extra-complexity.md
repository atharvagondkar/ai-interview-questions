---
title: 'Function calling already exists — when is MCP worth the extra complexity?'
group: AI Engineering
order: 214
---
# Function calling already exists — when is MCP worth the extra complexity?

> Category: Agents / MCP · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent platform has grown from 3 app-specific tools to 15 tools across dev-ops, database and observability systems, shared by two products. A teammate asks why you need MCP at all when models support function calling. Decide, with criteria and a migration path.

## Angle

Three layers: model intent, standardised connection, runtime control. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Separate layers: function calling = model emits structured intent; MCP = standard host/client/server connection to tools/resources/prompts; runtime = state, permissions, retries, approvals, audit. Model never speaks MCP directly.
- Native function calling wins when tools are few (<~5-8), stable, app-specific, latency-sensitive, one client/model, credentials already in app.
- MCP wins when integrations multiply/share across agents/models/teams: N agents × M tools hand-wiring becomes N+M servers; independent server deploy/versioning; discovery; reusable governance at server/gateway.
- Costs to price in: schema tokens every turn, discovery/selection degradation, extra hop latency, server ownership/versioning, security surface — protocol standard ≠ secure or reliable.
- Decision rule with numbers: count clients×tools, change rate, sharing, latency budget, credential isolation need; prototype both on same task suite measuring success, p95, cost/task.
- Migration: wrap highest-sharing/highest-churn integrations as MCP servers first, keep hot app-specific logic native; gateway policy-filtered discovery from day one.
- Evals: tool-selection accuracy, argument validity, task success, schema-token overhead, failure taxonomy per server; regression on tool description/schema changes.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / MCP
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 2 products × 15 tools native = 30 wirings to maintain; MCP = 3 domain servers + 2 hosts. If only 1 product and 4 stable tools, native saves a hop and schema overhead. Break-even is sharing×churn, not tool count alone: a shared database server updated once vs patched in every client is the quantified win; measure engineer-hours per integration change before/after.

The quantitative spine to state out loud is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Native-only with shared library', 'when': 'When one team owns all clients and tools are stable — a versioned internal SDK beats protocol overhead.'}
- {'title': 'MCP everywhere immediately', 'when': 'Only if platform mandate/multi-team sharing already exists; otherwise governance/catalog cost arrives before value.'}

## Traps

- Saying MCP filters tools to only relevant ones automatically — filtering is host/gateway work you build.
- Claiming MCP guarantees credential isolation/permissions — server/gateway must enforce.
- Comparing protocols by preference instead of clients×tools×churn×latency.
- Ignoring schema-token cost paid every turn.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on three layers: model intent, standardised connection, runtime control. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Separate layers: function calling = model emits structured intent; MCP = standard host/client/server connection to tools/resources/prompts; runtime = state, permissions, retries, approvals, audit. Model never speaks MCP directly.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Native function calling wins when tools are few (<~5-8), stable, app-specific, latency-sensitive, one client/model, credentials already in app. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Migration: wrap highest-sharing/highest-churn integrations as MCP servers first, keep hot app-specific logic native; gateway policy-filtered discovery from day one.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: MCP wins when integrations multiply/share across agents/models/teams: N agents × M tools hand-wiring becomes N+M servers; independent server deploy/versioning; discovery; reusable governance at server/gateway. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Costs to price in: schema tokens every turn, discovery/selection degradation, extra hop latency, server ownership/versioning, security surface — protocol standard ≠ secure or reliable.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around three layers: model intent, standardised connection, runtime control: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

So my answer is conditional: function calling for few stable app-specific tools, MCP when sharing and churn make N×M wiring the bottleneck — and I would prove it on task success, latency and cost per task, not architecture fashion.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Teja Konakalla — MCP agent platform post (practice-style, derived; not claimed as asked) — https://lnkd.in/p/dBsusaXk
