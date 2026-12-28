---
title: 'Team wants a knowledge graph ''for faster queries'': what do you ask before approving?'
group: AI Product Manager
order: 219
---
# Team wants a knowledge graph 'for faster queries': what do you ask before approving?

> Category: Knowledge graphs / product decision · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A team proposes a KG/GraphRAG build claiming faster, smarter answers. As PM, what evidence do you demand, how do you classify real user questions, and when do you say SQL or vector search is enough?

## Angle

Question-shape audit: hops, aggregation, semantic need, explainability. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Collect 30-50 real user questions from tickets/logs/interviews; classify: single-fact lookup, semantic similarity, 1-2 join structured, 3+ hop relationship, aggregation/OLAP, causal what-if, audit/explainability-required.
- Map shape to tool: vector for fuzzy semantic, SQL/warehouse for joins/aggregation, KG only for genuine multi-hop + dense interconnection + strict explainability; hybrid routing per shape.
- Baseline first: measure current SQL/vector success, latency, cost on those questions; KG must beat baseline on relationship slice without regressing single-fact slice.
- Total cost: ontology design, extraction/entity resolution, provenance validation, graph maintenance owner in month six, indexing/query cost multipliers vs vector.
- Pilot scope: one high-frequency entity/domain, decision-relevant traversals, traversed-subgraph audit trail; success bar and kill criteria pre-committed.
- Risks: correlation graph sold as causal reasoning, stale/conflicting edges, citations real but logic chain wrong, vendor ontology lock-in.
- Decision memo: question-shape distribution, baseline vs pilot metrics, ownership, expansion trigger — architecture follows topology of data/questions.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Knowledge graphs / product decision
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 40 questions classified — 22 single-fact, 8 semantic, 6 two-join, 4 multi-hop. KG pilot on multi-hop slice lifts success 35%→78% but indexing costs 4× vector; routing only multi-hop questions to graph keeps blended cost +18% for +11 points overall success. If multi-hop were 1/40, answer would be SQL+vector and no graph team.

The quantitative spine to state out loud is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'GraphRAG for everything', 'when': 'Only if most questions are relationship/global-synthesis and single-fact regression is acceptable/measured.'}
- {'title': 'Long-context stuffing', 'when': 'Small stable corpus with caching; fails ACL, freshness, scale and citation discipline.'}

## Traps

- Approving on 'graph is more advanced/faster' without question shapes.
- Ignoring ontology maintenance ownership.
- Citations as proof reasoning chain is correct.
- No baseline — pilot success unanchored.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on question-shape audit: hops, aggregation, semantic need, explainability. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Collect 30-50 real user questions from tickets/logs/interviews; classify: single-fact lookup, semantic similarity, 1-2 join structured, 3+ hop relationship, aggregation/OLAP, causal what-if, audit/explainability-required.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Map shape to tool: vector for fuzzy semantic, SQL/warehouse for joins/aggregation, KG only for genuine multi-hop + dense interconnection + strict explainability; hybrid routing per shape. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Risks: correlation graph sold as causal reasoning, stale/conflicting edges, citations real but logic chain wrong, vendor ontology lock-in.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Baseline first: measure current SQL/vector success, latency, cost on those questions; KG must beat baseline on relationship slice without regressing single-fact slice. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Total cost: ontology design, extraction/entity resolution, provenance validation, graph maintenance owner in month six, indexing/query cost multipliers vs vector.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around question-shape audit: hops, aggregation, semantic need, explainability: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

I would fund the graph only where question shape demands traversal and explainability, route everything else to SQL/vector, and make ownership part of the approval.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Nhung Nguyen — causal KG seed post (practice-style, study-derived) — https://lnkd.in/p/dh5MwNeF
