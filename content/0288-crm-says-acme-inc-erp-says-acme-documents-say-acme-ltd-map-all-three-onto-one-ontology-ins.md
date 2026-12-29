---
title: 'CRM says ''ACME Inc.'', ERP says ''Acme'', documents say ''ACME Ltd'': map all three onto one ontology instance with entity resolution, lineage and a human-review threshold — and say what you refuse to auto-merge'
group: Forward Deployed Engineering
order: 288
---
# CRM says 'ACME Inc.', ERP says 'Acme', documents say 'ACME Ltd': map all three onto one ontology instance with entity resolution, lineage and a human-review threshold — and say what you refuse to auto-merge

> Category: Entity resolution / ontology mapping · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are labelled unverified; hypothetical numbers are labelled.

## Prompt

CRM says "ACME Inc.", ERP says "Acme", and contract documents say "ACME Ltd". Map all three onto one ontology instance: mappings, entity resolution, lineage, human-review thresholds — and say what you refuse to auto-merge.

## Angle

identity is evidence, not label similarity: scored matching with a review band, reversible merges, lineage per fact, and explicit refusal

## Model solution — key points

- Separate the two problems. Mapping states how each source populates the ontology: CRM account key, ERP customer key and document party mention each map to the *Customer* class with their source keys retained. Entity resolution decides whether the three records denote one instance. Conflating them produces un-auditable merges.
- Identity conditions before similarity. Same string is not same entity, and different strings are not different entities. Define what makes two records the same customer: shared tax identifier, domain, address, contract references — evidence with defeaters (different tax IDs, distinct subsidiaries, a merger date). Label similarity is one weak signal among several.
- Pipeline: normalise (case, punctuation, legal suffixes — carefully, since Inc. versus Ltd can signal distinct entities), blocking to generate candidate pairs, matchers scoring name, domain, address and identifiers, then policy bands: auto-merge above a high threshold, human review in the middle band, new entity below. Thresholds are tuned on labelled pairs per domain; numbers quoted in posts are author claims, not constants.
- Refusal is designed, not accidental. Refuse to auto-merge when strong identifiers conflict, when evidence is name-only, when a parent/subsidiary relationship is plausible, or when the merge would fuse entities with separate contracts or tax registrations. Those go to reviewers with the evidence bundle attached.
- Merges are reversible and survivorship is explicit. The merged instance retains all source keys; per-attribute survivorship states which source wins (ERP for billing address, CRM for contacts, documents for legal name). A split path is tested, because a wrong merge corrupts every aggregate downstream.
- Lineage per fact. Every mapped fact carries provenance — source system, record, mapping version, extraction activity, timestamp (PROV-O) — so an agent answer about ACME traces to the CRM row, ERP record and contract clause that support it. Document extraction is schema-derived from the ontology and SHACL-validated before ingestion.
- Validation and drift: mapped instances pass SHACL shapes (exactly one tax ID where required, enumerated status), mapping coverage is accounted column by column, and source contract tests plus distribution monitors catch drift — a renamed column or new code-list value fails the build, not the agent.
- Measure precision first. Sample auto-merges for precision, review-band outcomes for threshold tuning, duplicate rate and split rate over time. In entity resolution, a false merge is usually costlier than a missed merge, so thresholds bias accordingly.

## Diagram

```text
CRM "ACME Inc."   ERP "Acme"   Docs "ACME Ltd"
      |               |               |
      v               v               v
Versioned mappings (source keys retained)
      |               |               |
      +-------+-------+---------------+
              v
Normalise -> block -> score evidence
              |
     +--------+---------+----------------+
     v                  v                v
Auto-merge        Human review      New entity
(high score,      (middle band,     (low score)
 no conflicts)     evidence bundle)
     |
     v
One ontology instance + lineage per fact
(reversible merge, survivorship rules)
```

## Worked example

Hypothetical numbers, labelled as such: 80,000 source records across the three systems. Blocking on normalised name, domain and tax ID produces candidate pairs; scoring auto-merges at or above 0.95 with no identifier conflicts, sends 0.80–0.95 to review (about 900 pairs), and creates new entities below 0.80. The ACME trio scores high on name and domain but the contract's tax identifier differs from the ERP record — a defeater — so it lands in review, where a human confirms ACME Ltd is a subsidiary: linked by a `subsidiaryOf` relationship, not merged. Precision sampling of auto-merges hypothetically finds 99.2% correct; the threshold stays, the review band absorbs the ambiguity, and every fact about either entity traces to its source. Thresholds and counts are illustrative; evidence, defeaters, bands and reversibility are the design.

## Alternates

- **Deterministic key matching only.** Wins when a shared identifier exists everywhere. Loses with documents and legacy systems, where mentions carry no keys.
- **LLM-as-matcher.** Wins for messy document mentions as one signal. Loses as sole arbiter: uncalibrated, unauditable, no refusal discipline. Use it inside scoring, gated by thresholds and review.
- **Leave duplicates, dedupe at query time.** Wins for a prototype. Loses on aggregates, lineage and every agent re-deciding identity privately.

## Traps

- Auto-merging on name similarity while tax identifiers conflict.
- Stripping legal suffixes blindly, erasing the Inc./Ltd distinction that signalled a subsidiary.
- Irreversible merges with source keys discarded.
- Thresholds copied from a blog post instead of tuned on labelled pairs.
- Lineage at table level only, so a wrong fact cannot be traced to its record.
- Optimising recall while false merges corrupt revenue aggregates.

## Follow-ups

**1. What evidence would make you refuse an auto-merge at score 0.97?**
Conflicting strong identifiers, plausible parent/subsidiary structure, separate contracts or tax registrations — defeaters override similarity.

**2. How do you tune the thresholds?**
Labelled pairs from review outcomes and sampling; precision targets for auto-merge, review-band width set by reviewer capacity and error cost. Revisit as sources drift.

**3. A merge turns out wrong six months later. Recovery?**
Split along retained source keys, reassign facts by lineage, notify consumers of the corrected instance, and add the pair as a labelled negative example.

**4. Where do documents fit the mapping?**
Extraction schema derived from the ontology, mentions mapped with source offsets, SHACL-validated before ingestion, provenance per extracted fact.

**5. How do you detect mapping drift across the three sources?**
Contract tests, schema/code-list diffs, coverage accounting, violation-rate and distribution monitors. Drift fails builds, not agents.

**6. Precision or recall — which do you optimise?**
Precision for auto-merge, because false merges corrupt aggregates and are hard to detect; recall is recovered through the review band.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Mapping vs entity resolution separation | 20 |
| Identity conditions, evidence and defeaters | 25 |
| Bands, thresholds, refusal discipline | 20 |
| Reversible merges, survivorship, lineage | 20 |
| Validation, drift, precision measurement | 15 |

## Closing

Three names, possibly one customer, possibly a parent and a subsidiary — the design must earn the merge. I map each source onto the ontology with source keys retained, then resolve identity on evidence: identifiers, domain, address and contracts, with defeaters that override name similarity. High scores with no conflicts auto-merge, the middle band goes to humans with an evidence bundle, and conflicting tax identifiers or plausible subsidiary structure are refused outright. Merges stay reversible, survivorship is explicit, and every fact carries lineage back to its CRM row, ERP record or contract clause. That is how "ACME Inc.", "Acme" and "ACME Ltd" become one instance — or a linked pair — without corrupting everything downstream.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Seed: Anurag Karuparti, 2026-12-28, ontology 5 pillars (pillar 4: instances, mappings, entity resolution, lineage) — https://lnkd.in/p/dJn2Z-2v (author framing, unverified)
- Primary: W3C R2RML (2012) https://www.w3.org/TR/r2rml/ · W3C PROV-O (2013) https://www.w3.org/TR/prov-o/ · W3C SHACL (2017) https://www.w3.org/TR/shacl/
