---
title: 'You must retire a core ontology term that 40 agents depend on: deprecate-never-delete, versioning, notification and migration plan'
group: System Design
order: 287
---
# You must retire a core ontology term that 40 agents depend on: deprecate-never-delete, versioning, notification and migration plan

> Category: Ontology governance / migration · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are labelled unverified; hypothetical numbers are labelled.

## Prompt

You must retire a core ontology term that 40 agents depend on — it conflates two meanings and is causing wrong answers. Give the deprecate-never-delete plan: versioning, notification, migration windows, telemetry, and what happens to historical answers and stragglers.

## Angle

an ontology term is a published API for meaning: deprecate with replacement honesty, notify machines, migrate by telemetry — never delete, never surprise

## Model solution — key points

- Frame it as an API breaking change whose clients are agents. Deleting or redefining the term in place breaks every citation and makes historical answers unexplainable; agents will not file tickets, they will improvise a replacement meaning. The contract is deprecate-never-delete.
- First, replacement honesty. Decide which case applies: exact replacement exists; the term splits into two successors with no exact equivalent (the conflation case); candidates exist but consumers must choose; or no replacement. A false exact-replacement pointer is worse than none, because consumers migrate confidently to a wrong meaning. Publish a decision guide with examples for the split.
- Version it as a major release. Meaning change is breaking by definition: new ontology version, changelog, competency-question tests updated, SHACL shapes and mappings revised. Consumers pin the version they were evaluated against, so nobody upgrades by surprise on release day.
- Deprecate, do not delete. The identifier persists forever, status flips to deprecated, replacement pointers or an explicit no-replacement note attach, and the old definition stays resolvable. Last quarter's answer citing the old term version must remain explainable to auditors.
- Notify machines, not just humans. Deprecation events publish to the registry or event stream agents subscribe to: old term, successors, effective date, migration guidance. Agent owners get tasks backed by usage telemetry showing their citations of the old term. Email alone notifies nobody who matters.
- Migrate by telemetry, not calendar. Open a window sized by consumer count and criticality; track old-term citations weekly per agent; help the long tail (orphaned agents get reassigned owners). Close the window when usage approaches zero — stragglers stay pinned and warned rather than broken.
- Protect the transition period. During the window, answers citing the old term carry a deprecation warning; new agents may not adopt the deprecated term (registry policy check in CI); dual-running definitions are explicit, never silent.
- Measure and close out: old-term citation rate, agents migrated, clarification rate on the split boundary, wrong-answer incidents attributable to the conflation. Publish a close-out note; the deprecated term remains in the registry permanently.

## Diagram

```text
Conflated core term (40 agents citing it)
        |
        v
Replacement analysis: split into two successors
        |
        v
Major release: deprecate (never delete) + pointers
        |
        +--> Notify agents via registry events
        +--> Migration window + decision guide
        +--> Telemetry: old-term citations per agent
        |
        v
Usage -> zero: close window, stragglers pinned+warned
Historical answers still resolve the old definition
```

## Worked example

Hypothetical numbers, labelled as such: *Customer* conflates billing account holder and shopper; 40 agents and 12 dashboards cite it. The split ships as ontology v5.0 with *AccountHolder* and *Shopper*, a decision guide, and a ninety-day window. Telemetry hypothetically shows old-term citations falling from 100% of relevant answers to 18% by day sixty; the tail is three agents whose owners left, reassigned from the orphan list, plus two dashboards nobody remembered. At day ninety, 38 agents have migrated, two remain pinned to v4 with warnings and named owners, and new-agent CI blocks adoption of the deprecated term. Historical answers citing *Customer* v4 still resolve. Numbers are illustrative; replacement honesty, machine notification and telemetry-gated closure are the plan.

## Alternates

- **Redefine in place.** Fast and silent. Loses provenance, breaks pinned evaluations, and leaves two meanings sharing one identifier across time.
- **Keep the term, add the two new ones.** Wins if the conflation is harmless. Loses here: the ambiguous term keeps attracting new use and wrong answers unless deprecated.
- **Big-bang cutover.** Wins only with few, coordinated consumers. With 40 agents it converts a migration into an outage.

## Traps

- Deleting the term or its definition once migration "looks done".
- Claiming an exact replacement for a split term.
- Notifying humans by email while agents learn nothing.
- Closing the window by date while telemetry shows live consumers.
- No version pinning, so evals become unrepeatable across the release.
- Letting new agents adopt the deprecated term during the window.

## Follow-ups

**1. Why never delete, even after everyone migrates?**
Citations in historical answers, dashboards and audits must resolve forever. Storage is cheap; unexplainable history is not.

**2. What if there is no replacement at all?**
Say so explicitly, with guidance on what to do instead and a longer window. Consumers improvising silently is the failure mode being prevented.

**3. How do agents consume the deprecation?**
Registry/event subscription: old identifier, successors, effective date, guidance. Pinned agents warn and keep working; owners receive telemetry-backed tasks.

**4. What makes this a major version rather than minor?**
The denotation of a published term is being retired and split; competency-question answers change. Additions are minor, meaning changes are major.

**5. Two agents refuse to migrate. Move?**
They stay pinned and warned with named owners and a risk note; the registry blocks new adoption. Forcing breakage to hit a date trades trust for tidiness.

**6. How do you prove the retirement helped?**
Conflation-attributable wrong answers and clarification rates before/after, old-term citation rate to zero, and competency-question tests passing on the successors.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Deprecate-never-delete rationale and provenance | 20 |
| Replacement honesty for the split case | 20 |
| Versioning, pinning, machine notification | 25 |
| Telemetry-gated migration window and stragglers | 20 |
| Metrics and close-out | 15 |

## Closing

Retiring a term 40 agents depend on is a breaking API change where the clients cannot complain — they improvise. So I deprecate and never delete: the identifier and its definition stay resolvable forever, successors are published with honest replacement semantics — a split, not a false exact match — and the change ships as a major, version-pinned release. Agents learn through registry events, owners get telemetry-backed migration tasks, and the window closes when citations reach zero, not when the calendar says so. Stragglers stay pinned and warned; new adoption is blocked in CI. Historical answers remain explainable, wrong answers from the conflation fall, and meaning evolves without breaking trust.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Seed: Anurag Karuparti, 2026-12-28, ontology 5 pillars (pillar 5: governance, deprecate never delete, notify agents) — https://lnkd.in/p/dJn2Z-2v (author framing, unverified)
- Primary: W3C OWL 2 (2012), ontology/version IRIs and deprecation https://www.w3.org/TR/owl-syntax/ · W3C SKOS (2009) https://www.w3.org/TR/skos-reference/
