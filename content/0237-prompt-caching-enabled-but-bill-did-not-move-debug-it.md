---
title: 'Prompt caching enabled but bill did not move: debug it'
group: AI Engineering
order: 237
---
# Prompt caching enabled but bill did not move: debug it

> Category: LLM cost / caching · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You enabled prompt caching for an agent with long system prompt + tool schemas, but cost is flat. Debug systematically and fix cache-aware context design.

## Angle

Prefix stability, write premium, TTL, minimum prefix, cache-aware pruning. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Measure first: log uncached input, cache-write, cache-read, output/reasoning tokens per request/task; hit rate, prefix length, TTL expiry pattern — bill decomposition before theories.
- Prefix stability: timestamps, user names, request IDs, dynamic tool lists near top break exact-prefix match; stable system/tools first, variable content last.
- Ordering: tools→system→messages conventions per provider, summarise/prune history after cached prefix, prompt compression before caching.
- Economics: cache write premium vs read discount, break-even reads within TTL, minimum prefix length, traffic cadence vs 5min/1h TTL choice — low-traffic prompts may never break even.
- Model/harness interactions: switching models mid-session destroys cache (model-isolated), effort/tool-schema changes invalidate; switch at workflow boundaries, recount tokens on tokenizer change.
- Semantic cache separate: threshold, never for user-specific answers, staleness/privacy; do not confuse with prompt cache in metrics.
- Verify fix: golden eval quality unchanged, cache-read share up, cost/successful task down, alert on hit-rate drop after prompt/tool releases.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: LLM cost / caching
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: prefix 18k tokens but timestamp + user name in first 200 tokens → hit rate 3%. Moving dynamic fields to end and freezing tool order lifts hit rate to 78%; cache reads priced ~0.1× input on provider checked in sweep (verify current primary pricing) cuts input cost ~65% on agent steps. Write premium recovered after 2 reads within TTL at current traffic; low-traffic tenant moved to shorter prefix/no cache.

The quantitative spine to state out loud is:

$$\text{break-even reads}=\frac{\text{cache-write premium per prefix}}{\text{uncached input cost}-\text{cache-read cost}}$$

Caching pays only after enough reads of the same prefix inside its TTL; below break-even the write premium is a tax, not a saving. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Semantic answer cache', 'when': 'Repetitive identical questions; wrong-match/privacy risk, different mechanism.'}
- {'title': 'Shorten prompt/tools instead', 'when': 'When prefix itself is bloat — cheapest token is never sent.'}

## Traps

- Quoting 90% cache discount without write premium/TTL/minimum.
- Dynamic content at top of prefix.
- Mid-session model switch destroying cache.
- Hit rate reported without cost/success.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on prefix stability, write premium, TTL, minimum prefix, cache-aware pruning. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Measure first: log uncached input, cache-write, cache-read, output/reasoning tokens per request/task; hit rate, prefix length, TTL expiry pattern — bill decomposition before theories.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Prefix stability: timestamps, user names, request IDs, dynamic tool lists near top break exact-prefix match; stable system/tools first, variable content last. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Semantic cache separate: threshold, never for user-specific answers, staleness/privacy; do not confuse with prompt cache in metrics.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Ordering: tools→system→messages conventions per provider, summarise/prune history after cached prefix, prompt compression before caching. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Economics: cache write premium vs read discount, break-even reads within TTL, minimum prefix length, traffic cadence vs 5min/1h TTL choice — low-traffic prompts may never break even.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around prefix stability, write premium, TTL, minimum prefix, cache-aware pruning: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Log the five token buckets, stabilise the prefix, check break-even reads within TTL, and keep pruning after the cached prefix.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Ashish Sahu seed; Kunal Keshav cost-levers post (practice-style) — https://www.linkedin.com/posts/kunalkeshav_aiengineering-llm-genai-activity-7529955303241723904-WysD
