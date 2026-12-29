---
title: 'An order must have exactly one customer and price must be > 0, but bad rows keep reaching the agent: SHACL vs OWL vs app-code checks — what goes where, and what runs in CI?'
group: AI Engineering
order: 286
---
# An order must have exactly one customer and price must be > 0, but bad rows keep reaching the agent: SHACL vs OWL vs app-code checks — what goes where, and what runs in CI?

> Category: Ontology engineering / validation · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are labelled unverified; hypothetical numbers are labelled.

## Prompt

An order must have exactly one customer and price must be above zero, but bad rows keep reaching the agent, which then quotes them confidently. SHACL versus OWL versus app-code checks: what goes where, what runs in CI, and what happens to violating data?

## Angle

OWL infers under open-world semantics; SHACL validates under closed-world semantics — put the gate where rejection actually happens

## Model solution — key points

- Start with the trap: OWL cardinality is not validation. Declare at most one customer per order in OWL and feed two customer identifiers, and the reasoner concludes they are the same individual — open-world semantics, no unique-name assumption, absence is not falsity. Anyone proposing OWL as the data gate has the semantics backwards.
- SHACL is the contract layer. Shapes state exactly one customer (`sh:minCount 1; sh:maxCount 1`), price a positive decimal, status in an enumerated set, closed shapes forbidding undeclared properties. Validation returns a violations report per record — deterministic, actionable, testable.
- OWL still earns its place for definitions and inference: typed relationships (`places`, `contains`, inverses), class hierarchy, disjointness, transitivity where true, and TBox consistency checking with a reasoner. SKOS handles labels and synonyms. Each standard answers its own question; none substitutes for another.
- App-code checks keep what is genuinely procedural and contextual: request-level authorisation, cross-system lookups, business rules needing live state. But rules scattered through services are untestable as a contract and invisible to other consumers, so anything statable as a data shape belongs in shapes.
- CI gates in order: parse and lint the ontology; reasoner consistency on the TBox; SHACL validation over positive fixtures that must pass and negative fixtures that must fail (two customers, zero price, free-text status); competency-question tests with expected answers; breaking-change diff against the previous release. Zero violations is a merge gate.
- Ingest path mirrors CI: mapped instances validate in stream or micro-batch before entering the graph agents query; violations quarantine with source record and report attached, owners fix mappings, reprocessing is idempotent. Bad data is parked visibly, never dropped silently and never served.
- LLM extraction gets the same treatment: derive the structured-output schema from the ontology, SHACL-validate extracted facts before ingestion, and measure violation and hallucinated-predicate rates. The ontology in a prompt is guidance; the shape check is enforcement.
- Version discipline: pin data to the ontology and shapes release it was validated against; standards status stated honestly (SKOS 2009, OWL 2 2012, SHACL 2017 Recommendations; SHACL 1.2 is a Working Draft).

## Diagram

```text
Source rows / extracted facts
        |
        v
Versioned mappings onto ontology instances
        |
        v
SHACL shapes gate ---- violations ---> Quarantine + report
        | conforming                      |
        v                                 v
Graph agents may query            Fix mapping, reprocess

CI: lint -> OWL reasoner consistency -> SHACL fixtures
    (positive pass, negative fail) -> CQ tests -> diff
```

## Worked example

Hypothetical numbers, labelled as such: a nightly extract delivers 12,000 orders; 37 have two customer links, 12 have zero or negative prices, 5 carry free-text statuses. Under OWL-only checking all 54 pass, with duplicate customers silently merged. With SHACL shapes in CI and at ingest, the 54 quarantine with per-record reports, the extract mapping is fixed at source, and the agent's graph contains only conforming orders. The negative fixtures stay in CI permanently: if a future shape edit accidentally permits two customers, the build fails before production does. Violation rate by source and shape becomes the drift alarm. Numbers are illustrative; the open- versus closed-world behaviour is standards-defined.

## Alternates

- **App-code validation only.** Wins for a single service with contextual rules. Loses as a shared contract: every consumer re-implements, rules drift, no fixture-tested gate.
- **Database constraints only.** Wins inside one relational store. Loses across sources, documents and extracted facts, and cannot express graph-shape rules or travel with the ontology.

## Traps

- Expecting OWL domain, range or cardinality to reject bad data; it infers instead.
- SHACL shapes with no negative fixtures, so a broken shape passes everything.
- Validating only in production, where violations become agent answers.
- Dropping violating rows silently instead of quarantining with reports.
- Putting every rule in app code, then discovering three services enforce three versions.

## Follow-ups

**1. Order arrives with no customer. OWL? SHACL?**
OWL: unknown, possibly exists unrecorded — no contradiction. SHACL `sh:minCount 1`: violation. Missing-value rejection is exactly the closed-world commitment.

**2. Where does "price above zero" belong if prices can be legitimately zero for promotions?**
In the shape, refined: positive price or an explicit promotion flag with its own shape. The rule gets more precise in the contract, not bypassed in code.

**3. What runs on an ontology pull request?**
Lint, reasoner consistency, SHACL positive/negative fixtures, competency-question tests, breaking-change diff. In that order, all gating merge.

**4. How do you validate streaming ingest at scale?**
Shape-targeted, incremental, partition-parallel validation in the pipeline; quarantine and idempotent reprocessing; full-graph audit on a schedule.

**5. When is app code the right home for a rule?**
Live-state, cross-system or authorisation-dependent checks. If it can be stated as a shape over the data, it belongs in shapes where every consumer shares it.

**6. How does this constrain LLM extraction?**
Schema derived from the ontology, output SHACL-validated before ingestion, violation rate measured. Prompt guidance plus deterministic gate, never prompt alone.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Open- vs closed-world semantics, OWL cardinality trap | 30 |
| Correct placement: SKOS / OWL / SHACL / app code | 25 |
| CI gate design incl. negative fixtures and CQ tests | 20 |
| Ingest quarantine, reprocessing, drift metrics | 15 |
| Standards status and version honesty | 10 |

## Closing

The bad rows reach the agent because the gate was placed where rejection does not happen. OWL reasons under open-world semantics: two customers merge, a missing customer is merely unknown. So definitions and inference live in OWL, labels in SKOS, and the data contract — exactly one customer, price above zero, enumerated status — lives in SHACL shapes that return violations. Those shapes run in CI over positive and negative fixtures alongside reasoner consistency and competency-question tests, and again at ingest, where violating records quarantine with reports instead of reaching the graph. App code keeps only genuinely contextual rules. Validate with SHACL, infer with OWL, and let CI prove both before an agent ever sees the data.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Seed: Anurag Karuparti, 2026-12-28, ontology 5 pillars (pillar 3: validate with SHACL, infer with OWL, checks in CI) — https://lnkd.in/p/dJn2Z-2v (author framing, unverified)
- Primary: W3C SHACL (2017) https://www.w3.org/TR/shacl/ · W3C OWL 2 (2012) https://www.w3.org/TR/owl-syntax/ · W3C SKOS (2009) https://www.w3.org/TR/skos-reference/
