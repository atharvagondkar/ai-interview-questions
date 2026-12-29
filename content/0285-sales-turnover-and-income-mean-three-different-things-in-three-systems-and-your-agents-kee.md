---
title: 'Sales, turnover and income mean three different things in three systems and your agents keep picking the wrong one: design the certified-term layer — ownership, synonyms, refusal path'
group: AI Product Manager
order: 285
---
# Sales, turnover and income mean three different things in three systems and your agents keep picking the wrong one: design the certified-term layer — ownership, synonyms, refusal path

> Category: Ontology / certified terms · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are labelled unverified; hypothetical numbers are labelled.

## Prompt

Sales, turnover and income mean three different things in three systems, and your agents keep picking the wrong one when executives ask about "sales". Design the certified-term layer: ownership, synonyms, competency questions, the refusal path, rollout, and the metrics that prove it works. Say what you would not build.

## Angle

meaning is a product surface: one owned definition per concept, scope proven by competency questions, ambiguity clarified or refused — never guessed

## Model solution — key points

- Diagnose before modelling: this is not a prompting problem. Three systems encode three legitimate quantities — CRM bookings, ERP invoiced turnover, recognised income — and the word "sales" is being asked to mean all of them. An agent choosing silently is making an undecided business decision. Name that plainly; it reframes the work from model tuning to product governance.
- Start from competency questions, not a taxonomy. Collect the ten to twenty questions executives actually ask ("What was recognised revenue last quarter by segment, excluding intercompany?"), each with fixture data and an expected answer. Scope is exactly the questions the release claims to answer; a term with no competency question does not belong yet.
- Certify concepts, not labels. Each certified term gets a stable identifier, one preferred label, admitted synonyms (SKOS altLabels), a definition with inclusions and exclusions, grain and time basis, a named owner, status and version. Bookings, invoiced turnover and recognised revenue become three certified terms; "sales" becomes an ambiguous synonym that triggers clarification because it maps to all three.
- Design the refusal path as a feature. No certified match, or two matches with different definitions, means clarify with both definitions shown or refuse and log the gap. The gap log is the certification backlog, ranked by question frequency and decision cost. Refusal rate is a product metric, not an embarrassment.
- Ownership with a tie-breaker. One accountable owner per term; finance owns recognised revenue, sales operations owns bookings. Where both meanings are legitimate, they are separate terms — shared ownership with no arbiter is how the mess formed.
- Rollout by decision value. Certify for one recurring executive decision first, prove competency-question tests pass in CI, then expand term by term. Reuse existing standards and vocabularies before minting; every minted term is a fork maintained forever.
- Metrics: certified-answer share, clarification and refusal rates with reasons, competency-question pass rate, wrong-definition incidents, definition-change lead time. Expect refusals to rise first — hidden ambiguity becoming visible is progress.
- What not to build: an enterprise-wide thousand-term taxonomy up front, a glossary wiki agents cannot cite by version, or a bigger prompt. Also do not expect the metrics semantic layer to fix this: it certifies calculations over concepts; here the concepts themselves are unsettled.

## Diagram

```text
Executive question ("sales?")
        |
        v
Competency questions + fixtures (scope)
        |
        v
Certified-term registry (owner, version, synonyms)
     |              |               |
  one match    ambiguous match   no match
     |              |               |
     v              v               v
Answer cites   Clarify with     Refuse + log gap
term version   definitions      (backlog)
```

## Worked example

Hypothetical numbers, labelled as such: the copilot answers 2,000 executive questions a month; sampling shows 18% cite a definition the asker did not intend. The team writes 14 competency questions, certifies the three revenue concepts with owners, and makes "sales" a clarifying synonym. After one quarter, hypothetically, certified-answer share is 87%, clarification is 9%, refusal 4%, and wrong-definition incidents in sampled answers fall below 2%. The refusal log shows the next backlog item clearly: "churn" means logo churn to sales and revenue churn to finance. Every number is illustrative; the sequence — questions first, concepts certified, ambiguity surfaced, backlog from refusals — is the answer's spine.

## Alternates

- **Semantic/metrics layer first.** Wins when concepts are settled and only calculations drift. Loses here, because precise arithmetic over mismatched concepts still answers the wrong question.
- **Glossary plus prompt instructions.** Wins for a single low-stakes agent. Loses on versioning, citation, refusal and drift — nothing is enforceable or measurable.

## Traps

- Certifying the label "sales" while its three meanings survive underneath.
- Writing competency questions after modelling, as documentation that cannot fail a release.
- Treating refusal as a defect and training the system back into guessing.
- Importing a huge taxonomy with no owners, questions or mappings.
- Silent definition edits: same term, new meaning, no version, history unexplainable.

## Follow-ups

**1. Finance and sales both claim ownership of "revenue". Move?**
Separate the legitimate meanings into distinct certified terms, each with one owner, and record the disagreement in the definitions. One arbiter for the shared label's clarification behaviour.

**2. Executives hate clarification questions. Response?**
Show the cost of the alternative: sampled wrong-definition answers. Offer a default only where a term is certified as the default for that audience, with the definition cited in the answer.

**3. How do competency questions become tests?**
Each maps to a query over fixture data with an expected answer, run in CI on every ontology change. A definition change that moves a fixture answer is a breaking change.

**4. Certified term versus certified metric?**
Term certifies meaning — what counts, grain, exclusions. Metric certifies calculation over settled concepts. Concept first, or the metric precisely computes the wrong thing.

**5. How do you prioritise the certification backlog?**
Question frequency times decision cost times current disagreement, sourced from the refusal and clarification log rather than committee opinion.

**6. When is a glossary enough?**
Human reference with no agents answering consequentially. The moment agents cite meaning, you need identifiers, versions, owners and refusal.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Diagnosis: undecided meaning, not a prompting problem | 20 |
| Certified-term design: identity, synonyms, exclusions, owner, version | 25 |
| Competency questions as executable scope/tests | 20 |
| Refusal/clarification path and backlog economics | 15 |
| Rollout, metrics, what not to build | 20 |

## Closing

I would not tune the prompt; I would settle the meaning. Three systems encode three legitimate quantities and one word is being asked to carry all of them, so the agent's silent choice is an undecided business decision. I start from the questions executives actually ask, turn them into competency questions with fixture tests, and certify bookings, invoiced turnover and recognised revenue as separate owned, versioned terms — with "sales" demoted to an ambiguous synonym that triggers clarification. No match means refuse and log the gap, and that log becomes the backlog. Success is certified-answer share rising, wrong-definition incidents falling, and ambiguity becoming visible instead of confident. That is the certified-term layer: meaning as a governed product surface, proven question by question.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Seed: Anurag Karuparti, 2026-12-28, ontology 5 pillars (pillar 1: synonyms collapsed to one certified term) — https://lnkd.in/p/dJn2Z-2v (author framing, unverified)
- Primary: W3C SKOS Reference (2009) https://www.w3.org/TR/skos-reference/ · Noy & McGuinness, Ontology Development 101 https://www.cin.ufpe.br/~in1116/aulas/ontology101.pdf
