---
title: 'Every answer has citations, but an audit finds a third don't support the claim: design citation verification and the failure policy'
group: AI Engineering
order: 312
---

# Every answer has citations, but an audit finds a third don't support the claim: design citation verification and the failure policy

> Category: Citation verification / groundedness · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the RAG triad originates with TruLens and all three legs are reference-free and typically LLM-judged, so grounded is not true, relevant is not complete, and high context relevance hides the context-recall blind spot — the recall blind spot. Thresholds and chunk-size defaults in LinkedIn posts are author claims, not norms. Citations are not groundedness: presence, validity, support and groundedness are four different measurements. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your RAG product attaches citations to every answer, and users trust it for that reason. A manual audit finds roughly a third of citations do not actually support the claim they are attached to. Design the citation verification system and the failure policy for unsupported claims.

## Angle

citations are not groundedness: separate presence, validity, support and groundedness, verify claim-to-span entailment mechanically where possible, and make the failure policy a priced risk decision, not a prompt instruction

## Model solution — key points

- Name the four measurements the audit conflated. Citation presence: an answer carries citation markers. Citation validity: each marker resolves to a real document/chunk/span that was actually in context. Citation support: the cited span entails the claim it is attached to. Answer groundedness: every claim in the answer is supported by the retrieved context, cited or not. The product measured the first and users assumed the fourth. The audit finding — a third of citations not supporting their claim — is a support failure, and it is the normal failure mode: models attach citations to loosely related chunks, blend two documents into one claim, or fabricate a number inside an otherwise cited paragraph. Even vendor citation features that guarantee the cited text is real do not guarantee entailment; verification is still yours to build.

- Make claims and spans addressable before verifying anything. Ingestion assigns stable doc/chunk/span IDs with version, effective-date, ACL and provenance metadata; retrieval logs exactly which spans entered the prompt (assembly manifest); generation must bind each claim to span IDs, not free-text source names. Mechanical checks come first because they are cheap and exact: cited ID exists, was in the assembled context, belongs to a document the user may see, and is the current version. A citation to a span never retrieved, or to a superseded version, fails validity before any model judges entailment.

- Verify support at claim level. Extract atomic claims from the answer (one verifiable assertion each), align each claim to its cited span, and score entailment: supported, partially supported, unsupported, contradicted. Deterministic validators handle what models judge badly: numeric exact-match with sign/period/unit checks, date and identifier matching, quoted-text substring checks. An LLM entailment judge handles the semantic residue, but calibrate it against human-labelled claim-span pairs and report its sensitivity and specificity — a verifier that misses unsupported claims (false negatives) is a safety hole, while one that flags supported claims (false positives) taxes every good answer with rewrites. Budget verifier recall explicitly: at audit scale, catching most unsupported claims with a measured false-flag rate beats an unmeasured perfect-sounding judge.

- Design the failure policy by risk tier, not one rule for all claims. Advisory surfaces: drop or caveat the unsupported claim and log it. Guarded surfaces: regenerate once with the failing claim and its span highlighted, re-verify, and strip what still fails. Strict surfaces (financial, legal, medical, eligibility): block the answer or escalate to a human when a load-bearing claim is unsupported or contradicted; numeric claims that fail deterministic validation never ship. Contradictions between sources are a separate policy: surface the conflict with authority and effective dates instead of silently picking one. Abstention — 'the documents do not cover this' — must be a first-class outcome, or every verification failure becomes pressure to fabricate support.

- Close the loop upstream, because verification alone treats symptoms. A third unsupported usually means retrieval returned loosely related chunks and the model cited what it had: measure citation support by query slice, document type and retrieval rank; feed failures into chunking (span boundaries that split claim from evidence), reranking, and context assembly. Track the metrics that replace presence: citation precision (supported citations / all citations), citation completeness (supported claims carrying a citation / all supported claims), unsupported-claim rate, contradiction rate, and abstention correctness on unanswerable questions. Gate releases on these on a golden set, and sample production continuously — reference-free groundedness sampling for monitoring, human-audited claim support for the number you quote.

- Price the verifier honestly. Claim extraction plus entailment judging adds latency and token cost per answer; tier it — mechanical and numeric checks always, LLM entailment on load-bearing claims and sampled low-risk traffic, full verification where one unsupported claim is expensive. Cache verdicts by claim-span pair hash so repeated answers do not re-pay. Report cost per verified answer alongside support rates, so the policy conversation is about priced risk, not about whether verification is 'worth it' in the abstract.

- Roll out without breaking trust twice. Start in shadow mode: verify, log, do not block; compare verifier verdicts with a fresh human audit to calibrate thresholds per tier. Then enforce advisory, then guarded, then strict, watching answer rate, abstention rate and user correction rate at each step — a policy that blocks a third of answers overnight has confused the audit rate with the load-bearing rate. Publish internally what changed: citations now mean support-checked, with the measured residual unsupported rate stated, because the original sin was implying a guarantee nobody had measured.

$$ \text{citation precision} = \frac{\text{supported citations}}{\text{all citations}} \qquad \text{faithfulness} = \frac{\text{supported claims}}{\text{total claims}} \qquad \text{presence} = 1 \nRightarrow \text{support} $$

## Diagram

```text
answer ──► atomic claims ──► claim-to-span binding (doc/chunk/span IDs)
                              │
        mechanical validity ──┤ cited ID exists? was in context? current version? ACL ok?
        deterministic checks ─┤ numbers/dates/IDs exact (sign, period, unit)
        entailment judge ─────┘ supported / partial / unsupported / contradicted
                              │
   policy by risk tier: advisory drop/caveat · guarded regenerate+strip
                        strict block/escalate · contradiction surface conflict
   gates: citation precision · completeness · unsupported-claim rate · abstention
```

## Worked example

Hypothetical worked example (illustrative numbers only): an audit of 300 answers finds 900 citations, of which a hypothetical 300 (one third) do not support their claim — citation precision 0.67 despite 100% presence. Shadow verification with mechanical ID checks plus calibrated entailment judging flags a hypothetical 270 of the 300 unsupported (90% verifier recall) at a 4% false-flag rate on supported claims. Policy by tier: hypothetical advisory traffic drops or caveats flagged claims, guarded traffic regenerates once and strips residual failures, strict numeric claims block on deterministic mismatch. Residual shipped unsupported rate falls to a hypothetical 30 of 900 citations before upstream chunking fixes, and the team reports that residual instead of claiming citations now guarantee truth. Numbers invented; the transferable design is presence/validity/support/groundedness separation, claim-span binding with stable IDs, deterministic-plus-judged verification with measured sensitivity/specificity, and a risk-tiered failure policy. Thresholds from LinkedIn posts are author claims, not norms.

## Alternates

- **Prompt-only fix: instruct the model to cite only supporting spans** — Wins as a same-day mitigation and genuinely reduces loose citation; loses as the system, because nothing measures compliance and the model cannot audit its own entailment — the audit finding recurs silently.

- **Remove citations until verification is perfect** — Wins briefly on strict surfaces where wrong citations create liability; loses everywhere else, because verified citations are how users check answers, and perfection is not on offer — measured residual risk is.

## Traps

- Treating citation presence as groundedness — the original bug: markers measured, entailment never checked.

- Asking the generating model to self-certify its citations in the same prompt; the verifier needs independent claim extraction and calibrated entailment, or it ratifies its own fabrications.

- One failure policy for all claims: blocking advisory answers like regulated ones destroys answer rate; caveating regulated claims like advisory ones ships liability.

- LLM-judging numbers, dates and identifiers that deterministic exact-match checks settle exactly, including sign, period and unit.

- Verifying forever without fixing upstream retrieval and chunk boundaries that keep handing the model loosely related spans to cite.

## Follow-ups

**1. How do you calibrate the entailment judge?** Human-labelled claim-span pairs sampled from production, stratified by claim type; report sensitivity, specificity and agreement per slice; re-calibrate on model or prompt change. An uncalibrated judge score is not evidence.

**2. The verifier flags 30% of answers on day one. Ship the block?** No: shadow first, separate load-bearing from decorative claims, enforce by tier. The audit rate is citation-level; blocking is answer-level. Measure answer-rate and abstention impact before strict enforcement.

**3. Two retrieved sources contradict each other and both support opposite claims. Policy?** Contradiction is not unsupported: surface the conflict with source authority and effective dates, prefer the governing source by policy, abstain or escalate where authority is unclear. Never silently merge.

**4. What latency budget does verification get?** Tier it: mechanical and numeric checks inline always; entailment judging parallel per claim, cached by claim-span hash, full only for strict surfaces and sampled traffic. Report cost and p95 added latency per verified answer.

**5. How is this different from faithfulness or groundedness scoring?** Faithfulness/groundedness scores claims against all retrieved context; citation support scores each claim against its cited span. An answer can be grounded yet miscited, or well-cited on shown claims while an uncited claim floats. Measure both.

**6. Users loved the citations. Does admitting a third were wrong hurt trust?** Less than the next audit by a customer. Restate what citations now guarantee — support-checked with a measured residual rate — and show the metric. Unmeasured guarantees are the trust risk.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Diagnosis / framing | 20 | Names the real mechanism (support vs presence; proxy-metric fragmentation), not symptoms |
| System / evaluation design | 30 | Claim-span binding, calibrated verification, tiered policy — or joint end-to-end golden-set scoring, sliced |
| Metrics and gates | 20 | Precision/completeness/unsupported rate, or recall/correctness/faithfulness jointly; bars priced, not copied |
| Failure modes and traps | 15 | Contradiction, abstention, judge capture — or confounders, slice collapse, migration discipline |
| Trade-offs and rollout | 15 | Latency/cost tiering, shadow mode, rollback; honest residual-risk statement |


## Closing

I would start by separating four measurements the product conflated: citation presence, citation validity, citation support, and answer groundedness. The audit found a support failure, so the fix is claim-level verification: stable span IDs from ingestion, an assembly manifest of what entered the prompt, atomic claim extraction, mechanical validity checks, deterministic numeric validation, and a calibrated entailment judge whose sensitivity and specificity are measured against human labels. Then the failure policy is priced by risk tier — drop or caveat on advisory surfaces, regenerate and strip on guarded ones, block or escalate load-bearing unsupported claims where one error is expensive — with abstention as a first-class outcome. Verification ships in shadow mode first, gates on citation precision and unsupported-claim rate replace presence, and upstream chunking and retrieval get fixed from the failure slices. Citations should mean support-checked, with the residual rate stated.

## Sources

- Greg Coquillo, "How RAG actually works?", 2026-12-28, https://lnkd.in/p/dh96eY7z — seed explainer; 8 steps plus triad, triad unattributed in the post, image contents not text-verifiable and not taught from here.
- Primary: TruLens RAG Triad documentation, https://www.trulens.org/getting_started/core_concepts/rag_triad/ — origin of the triad; claim-decomposition groundedness; reference-free limits.
- Primary: RAGAS metrics documentation, https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/ — faithfulness, context precision, context recall.
- Primary: Anthropic, Contextual Retrieval, https://www.anthropic.com/engineering/contextual-retrieval — contextual chunk prefixes, hybrid retrieval, reranking; recall-at-20 failure metric on stated corpora.
- Primary: Anthropic Citations documentation, https://platform.claude.com/docs/en/build-with-claude/citations — cited text guaranteed real; entailment not guaranteed. Citations are not groundedness.
- Creator evidence, author claims unverified: Praveen Kasthana (slug-derived), https://www.linkedin.com/posts/praveenkasthana_why-citations-alone-dont-solve-hallucination-activity-7430091676431450112-hNfe ; Nirav Vaghasiya on chunk-size sweeps, https://www.linkedin.com/posts/niravrvaghasiya_artificialintelligence-machinelearning-activity-7495351827136430082-GfXb . Thresholds and defaults in LinkedIn posts are author claims, not norms.

