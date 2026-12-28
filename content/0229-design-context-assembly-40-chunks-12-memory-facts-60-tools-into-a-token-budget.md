---
title: 'Design context assembly: 40 chunks, 12 memory facts, 60 tools into a token budget'
group: AI Engineering
order: 229
---
# Design context assembly: 40 chunks, 12 memory facts, 60 tools into a token budget

> Category: Context engineering · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design context assembly for an enterprise agent retrieving 40 chunks, 12 memory facts and a 60-tool catalogue into a fixed token budget. What is deterministic, what is ranked, how do you unit-test it?

## Angle

Context assembly as deterministic, versioned, unit-tested function. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Inputs with metadata: chunks (score, source, ACL, recency, provenance), memory facts (confidence, validity, scope), tools (risk tier, schema tokens), system/policy, user turn, budget.
- Deterministic layer: ACL/tenant filtering before ranking, policy/system pinned, tool allowlist by task/role, deduplication, conflict flags, ordering rules, trust labels per block, hard budget caps per section.
- Ranked layer: relevance×authority×recency scoring, diversity (MMR) to avoid 40 near-duplicates, memory relevance to task, tool selection/search instead of all 60 schemas.
- Budget allocation explicit: e.g. system/policy 8%, tools 15%, retrieved evidence 45%, memory 10%, history summary 12%, output reserve 10%; overflow drops lowest-value blocks, never policy/evidence citations silently.
- Cache awareness: stable prefix (system, tool schemas for allowed set) first for prompt-cache hits; variable retrieved content after; summarise history after cached prefix.
- Unit tests: golden assembly cases — ACL leak, duplicate chunks, stale memory, tool overflow, conflict pair, budget edge; assert exact block inclusion/order/labels; version assembly function, regression in CI.
- Observability: tokens per section, dropped-block reasons, retrieval recall, answer faithfulness by assembly version; A/B assembly changes like code.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Context engineering
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 32k budget. Policy/system 2.5k pinned, allowed tools 11/60 schemas 3.8k, evidence top chunks after dedupe/MMR 14k with citations, memory 6/12 facts 1.2k, history summary 3k, user+output reserve 7.5k. Test case with restricted HR chunk: ACL filter removes before ranking, assembly snapshot asserts absence — a prompt instruction alone would fail this test.

The quantitative spine to state out loud is:

$$\text{overspend bound}\le\sum_{\text{in-flight}}(\text{reserved}-\text{actual})^{+}\quad\text{with fail-closed admission}$$

Because output tokens are unknown at admission, enforcement is reservation plus settlement; the design goal is a bounded, auditable overspend window, not exact pre-pricing. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Stuff everything, rely on long context', 'when': 'Small corpus, low stakes; cost/latency/ACL/noise usually kill it at enterprise scale.'}
- {'title': 'LLM summarises context ad hoc', 'when': 'Flexible but non-deterministic, untestable, cache-hostile as sole mechanism.'}

## Traps

- String concatenation called context engineering.
- ACL as prompt instruction instead of pre-filter.
- All 60 tool schemas every turn.
- No assembly versioning/tests — regressions invisible.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on context assembly as deterministic, versioned, unit-tested function. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Inputs with metadata: chunks (score, source, ACL, recency, provenance), memory facts (confidence, validity, scope), tools (risk tier, schema tokens), system/policy, user turn, budget.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Deterministic layer: ACL/tenant filtering before ranking, policy/system pinned, tool allowlist by task/role, deduplication, conflict flags, ordering rules, trust labels per block, hard budget caps per section. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Unit tests: golden assembly cases — ACL leak, duplicate chunks, stale memory, tool overflow, conflict pair, budget edge; assert exact block inclusion/order/labels; version assembly function, regression in CI.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Ranked layer: relevance×authority×recency scoring, diversity (MMR) to avoid 40 near-duplicates, memory relevance to task, tool selection/search instead of all 60 schemas. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Budget allocation explicit: e.g. system/policy 8%, tools 15%, retrieved evidence 45%, memory 10%, history summary 12%, output reserve 10%; overflow drops lowest-value blocks, never policy/evidence citations silently.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around context assembly as deterministic, versioned, unit-tested function: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Treat context assembly as code: deterministic policy/budget/order, ranked evidence within it, snapshot-tested and versioned like any production function.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Kehinde Ogunlowo — Twelve Planes / context assembly post (practice-style) — https://www.linkedin.com/posts/kehinde-ogunlowo_agenticai-aiarchitecture-llmops-activity-7501647948691189760-PaWb
