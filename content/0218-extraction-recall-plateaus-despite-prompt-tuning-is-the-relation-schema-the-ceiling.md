---
title: 'Extraction recall plateaus despite prompt tuning: is the relation schema the ceiling?'
group: AI Engineering
order: 218
---
# Extraction recall plateaus despite prompt tuning: is the relation schema the ceiling?

> Category: Knowledge graphs / extraction · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your KG extraction recall has plateaued after weeks of prompt tuning. How do you test whether the relation schema itself caps recall, and what do you change first?

## Angle

Claim-coverage diagnostic before prompt optimisation. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Hypothesis split: extraction misses claims vs schema has no slot to represent them vs entity linking/normalisation drops them — measure each separately.
- Diagnostic: humans list every claim in a stratified sample of documents; annotators mark representable-in-schema or not; representable fraction = recall ceiling under perfect extraction.
- Slice ceiling by relation type/domain/document type; inspect unrepresentable claims for missing relations, qualifiers (time, negation, magnitude, condition), or entity types.
- Fix order: widen schema where unrepresentable claims are decision-relevant; add qualifier/edge attributes before adding vague relations; version schema and backfill/re-extract affected corpus.
- Guard precision: ontology-constrained extraction, SHACL/schema validation, provenance per triplet, weak-evidence rate reported; widening schema without validation creates graph swamp.
- Eval: claim recall, triplet precision, provenance quality, downstream QA/traversal success — not extraction F1 alone; regression set frozen before schema change.
- Cost: re-extraction, ontology maintenance owner, migration of existing edges; narrow schema may be right if missing claims do not change decisions.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Knowledge graphs / extraction
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 200 sampled claims, humans find 62% representable in current schema; extractor recall is 58% — prompt tuning can gain at most 4 points. Adding 3 relations + time/negation qualifiers lifts representable to 89%; re-extraction reaches 81% recall at similar precision. The schema, not the prompt, was the ceiling — quantified before spending more on tuning.

The quantitative spine to state out loud is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Bigger model / more prompt iterations', 'when': 'Right only if representable fraction is high and extractor misses representable claims.'}
- {'title': 'Free-form triples, schema later', 'when': 'Useful for exploration; unmanageable governance/precision at production scale.'}

## Traps

- Tuning prompts against an unmeasured ceiling.
- Widening schema with vague RELATED_TO edges that destroy query precision.
- Reporting recall without provenance/precision.
- No schema versioning/backfill plan.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on claim-coverage diagnostic before prompt optimisation. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Hypothesis split: extraction misses claims vs schema has no slot to represent them vs entity linking/normalisation drops them — measure each separately.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Diagnostic: humans list every claim in a stratified sample of documents; annotators mark representable-in-schema or not; representable fraction = recall ceiling under perfect extraction. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Eval: claim recall, triplet precision, provenance quality, downstream QA/traversal success — not extraction F1 alone; regression set frozen before schema change.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Slice ceiling by relation type/domain/document type; inspect unrepresentable claims for missing relations, qualifiers (time, negation, magnitude, condition), or entity types. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Fix order: widen schema where unrepresentable claims are decision-relevant; add qualifier/edge attributes before adding vague relations; version schema and backfill/re-extract affected corpus.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around claim-coverage diagnostic before prompt optimisation: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Measure representability first: if perfect extraction still misses the claims that matter, fix the schema — prompts cannot extract what the graph cannot say.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Nhung Nguyen — relation-schema ceiling post (practice-style, study-derived) — https://www.linkedin.com/posts/nhung-nguyen-99758bb_healthcareai-clinicalreasoning-knowledgegraphs-activity-7471953652698660864-HcbD
