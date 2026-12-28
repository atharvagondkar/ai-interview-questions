---
title: Your RAG triad is all green but answers are wrong: diagnose
group: AI Engineering
order: 204
---
# Your RAG triad is all green but answers are wrong: diagnose

> Category: RAG evaluation / debugging · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your RAG dashboard shows context relevance, groundedness/faithfulness and answer relevance all comfortably green, yet users keep reporting wrong answers. Diagnose how this can happen and what you would measure and fix.

## Angle

The triad measures relationships between query, retrieved context and answer — it never checks whether the context itself is true, current or complete. The interviewer wants you to find the blind spots outside the triangle, and to distrust the judge that computes the scores.

## Model solution — key points

- **Start from what the triad cannot see.** Context relevance asks "is this chunk about the query?", groundedness asks "does the answer follow from the chunk?", answer relevance asks "does the answer address the query?". None asks "is the chunk correct, current, authoritative and sufficient?". A perfectly grounded answer from an outdated policy document is wrong with excellent scores.
- **Blind spot 1 — wrong or stale source, faithfully reproduced.** Duplicate documents with conflicting versions, superseded policies still indexed, scraped pages that were wrong at source. Fix at the corpus layer: source authority ranking, versioning with effective dates, deduplication and conflict detection, deletion propagation verified by tests — then measure correctness against ground truth on a labelled slice, not just groundedness.
- **Blind spot 2 — incompleteness: the triad scores what was retrieved, not what was missed.** If the decisive chunk (the exception clause, the second half of a procedure) never surfaces, the answer can be relevant, grounded and incomplete in a way that changes the decision. Measure context recall against labelled supporting passages, and answer completeness against a rubric of required points; inspect recall@k by query type, especially multi-hop questions.
- **Blind spot 3 — partial groundedness hidden by binary scoring.** An answer with five claims, four supported and one invented, may pass a binary faithfulness check or average out. Decompose answers into claims and score claim-level support; report the fraction of unsupported claims and, more importantly, whether the unsupported claim is the load-bearing one (the number, the date, the eligibility rule).
- **Blind spot 4 — the judge is the weak link.** Triad scores usually come from an LLM judge with verbosity, position and self-preference biases, grading on a rubric it may apply inconsistently. Calibrate the judge against human labels, report agreement (for example Cohen's kappa), use binary criteria with examples, and re-audit after any judge model change. Green scores from an uncalibrated judge are decoration.
- **Blind spot 5 — distribution mismatch.** The eval set is clean, head-distribution questions; production has typos, multi-intent queries, rare entities, other languages and adversarial phrasing. Slice scores by query type and mine production failures — corrections, escalations, thumbs-down — into new eval slices. Averages over the wrong population are how dashboards stay green during incidents.
- **Blind spot 6 — correct retrieval, wrong reasoning.** The right chunks are present but the model misreads a table, drops a negation, merges two entities or does faulty arithmetic over retrieved numbers. Groundedness judges often miss this. Add answer-correctness checks on labelled cases, numeric-consistency checks, and citation verification: does the cited span actually entail the claim?
- **Diagnostic sequence in practice.** Reproduce 20–30 user-reported wrong answers; for each, label the failure layer (corpus, retrieval recall, retrieval precision, generation reasoning, judge error, stale cache). Count layers before fixing anything. Then add the missing measurement for the dominant layer — correctness, recall or claim-level support — as a permanent dashboard slice with its own bar.
- **Keep the triad, demote it.** It remains useful for regression detection and layer isolation, but launch and quality decisions need correctness against ground truth where available, completeness, claim-level support and production outcome signals alongside it.

## Worked example

Hypothetical worked example (illustrative numbers only): a benefits assistant shows context relevance 0.92, groundedness 0.94, answer relevance 0.90, yet HR reports wrong leave-entitlement answers. Sampling 40 wrong answers: 18 cite last year's policy PDF still in the index alongside the current one (grounded, relevant, stale); 12 miss an exception clause in a separate document, so answers are incomplete; 6 contain one unsupported number inside otherwise supported text; 4 are judge errors where humans mark the answer ungrounded but the judge passed it. Fixes in order: version-aware ingestion with effective-date filtering and deletion tests; context-recall measurement and multi-document retrieval for exception-bearing queries; claim-level groundedness with load-bearing-claim flagging; judge recalibration. The triad barely moves — it was never measuring the failing things.

## Alternates — when each wins

- **Add a correctness metric against labelled answers** — Wins when ground truth exists for a representative slice; it is the only direct check that green means right.
- **Replace judge scoring with deterministic/citation checks** — Wins for numeric, date and eligibility answers where entailment against cited spans can be verified mechanically or with NLI models.
- **Human audit programme instead of new metrics** — Wins when volume is low and stakes are high; sampled expert review catches failure classes no metric anticipated, at higher unit cost.

## Common traps

- Tuning chunking or prompts before labelling which layer actually failed.
- Treating groundedness as correctness — faithfully repeating a wrong source.
- Binary faithfulness that hides one invented, load-bearing claim.
- Trusting judge scores with no human-agreement measurement.
- Averaging over head queries while production failures live in the tail.

## Follow-ups

- **How do you measure context recall without labelled passages?** — Pointer: label a modest golden slice properly; use judge-estimated recall and production failure mining as supplements, not substitutes.
- **Two indexed documents contradict each other. What should the system do?** — Pointer: authority and recency ranking, surface the conflict or abstain on high-stakes answers, and fix ingestion so superseded versions leave the index.
- **Your judge agrees with humans 70% of the time. Usable?** — Pointer: for trend detection maybe, for launch gating no; tighten rubric to binary criteria, add examples, change judge family, re-measure.
- **Answers are grounded and complete but users still unhappy. Now what?** — Pointer: look outside quality — latency, tone, formatting, refusal rate, and whether the answer solves the underlying task.
- **How do you catch stale-corpus answers in production automatically?** — Pointer: effective-date metadata on chunks, freshness slices in evals, and alerts when answers cite superseded versions.
- **Which single metric would you add first?** — Pointer: claim-level unsupported-claim rate weighted by claim importance, or correctness on a labelled slice — justify by the dominant failure layer you found.

## Closing (60–90 seconds)

"The triad can be all green while answers are wrong because it never checks truth, currency or completeness — only that the answer follows from whatever was retrieved and sounds relevant. So I would reproduce real wrong answers and label the failing layer: stale or conflicting sources faithfully reproduced, missing chunks the triad cannot see, one unsupported load-bearing claim inside a passing answer, or an uncalibrated judge grading its own biases. Then I would add the missing measurements — correctness on a labelled slice, context recall, claim-level support, judge–human agreement — each sliced, each with its own bar. Keep the triad for regression detection; stop letting it certify quality alone."

## Source

Paraphrased from: Mahdi Habibi — LinkedIn — [source post](https://www.linkedin.com/pulse/your-rag-triad-all-green-answers-still-wrong-mahdi-habibi-vg19e) — practice-style study article on RAG-triad blind spots; the solution above is original.
