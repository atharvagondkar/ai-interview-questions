---
title: 'Document-level security in RAG probed twice: ACLs, revocation and cache leakage'
group: Forward Deployed Engineering
order: 244
---
# Document-level security in RAG probed twice: ACLs, revocation and cache leakage

> Category: Enterprise RAG security · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

HR/Finance/Legal/Engineering documents share one vector DB; engineering staff receive restricted HR chunks. Design ACL enforcement, revocation propagation and audit without destroying latency.

## Angle

Permission pre-filter in retrieval, revocation lifecycle, denied-access audit. Strong answers design for the customer's real systems: permission boundaries, failure injection, verification after write, and a rollback the customer's operators can actually run. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- ACL model: every chunk carries tenant/department/role/user ACL metadata from source system; identity propagated from IdP, group membership resolved at query time.
- Enforcement point: pre-filter inside retrieval (metadata filter in vector search), re-check before generation/context assembly; never post-hoc prompt instruction, never retrieve-then-hide.
- Performance: selective ACLs and filter selectivity, partitioned indexes per tenant/sensitivity tier where needed, ANN filter recall testing, latency budget.
- Revocation lifecycle: permission change propagates to index metadata, semantic/answer caches, embeddings, previously generated answers/shared links; tombstone deleted docs everywhere incl. backups policy.
- Cache safety: cache key includes ACL scope/identity class; no cross-tenant semantic cache hits; cache invalidation on ACL change.
- Audit: denied-access logging, who retrieved what chunk for which answer, anomaly alerts (bulk HR queries by engineering), periodic access recertification.
- Eval/red-team: permission-negative test set per role, prompt injection trying to exfiltrate restricted chunks, metadata spoofing, stale group membership.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Enterprise RAG security
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: engineer queries 'salary bands' — retrieval pre-filter excludes HR-restricted chunks before ANN search, returns only public policy doc; denied HR chunk IDs logged for audit without leaking content. Employee transfers HR→Engineering: group change invalidates cached answers keyed to HR scope within minutes, index metadata updated, re-test with permission-negative suite before release.

The quantitative spine to state out loud is:

$$\text{break-even reads}=\frac{\text{cache-write premium per prefix}}{\text{uncached input cost}-\text{cache-read cost}}$$

Caching pays only after enough reads of the same prefix inside its TTL; below break-even the write premium is a tax, not a saving. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Separate index per department', 'when': 'Strong isolation, simpler ACL; loses cross-department search and duplicates pipeline.'}
- {'title': 'Post-retrieval filtering only', 'when': 'Acceptable only as defence-in-depth second layer, never sole control — leaks via ranking/cache/logs.'}

## Traps

- Prompt says 'do not reveal HR data' as ACL.
- Semantic cache shared across permission scopes.
- Revocation updates source but not index/cache.
- No permission-negative evals.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on permission pre-filter in retrieval, revocation lifecycle, denied-access audit. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: ACL model: every chunk carries tenant/department/role/user ACL metadata from source system; identity propagated from IdP, group membership resolved at query time.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Enforcement point: pre-filter inside retrieval (metadata filter in vector search), re-check before generation/context assembly; never post-hoc prompt instruction, never retrieve-then-hide. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Audit: denied-access logging, who retrieved what chunk for which answer, anomaly alerts (bulk HR queries by engineering), periodic access recertification.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Performance: selective ACLs and filter selectivity, partitioned indexes per tenant/sensitivity tier where needed, ANN filter recall testing, latency budget. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Revocation lifecycle: permission change propagates to index metadata, semantic/answer caches, embeddings, previously generated answers/shared links; tombstone deleted docs everywhere incl. backups policy.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around permission pre-filter in retrieval, revocation lifecycle, denied-access audit: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Pre-filter by ACL inside retrieval, re-check before generation, propagate revocation to every cache/index, and audit denied access — security at data layer, not prompt layer.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Ketan Sagare — enterprise RAG access-control post (practice-style) — https://www.linkedin.com/posts/ketan-sagare-15b4a9157_genai-interview-question-series-interviewer-activity-7493130392443744256-vPmx
