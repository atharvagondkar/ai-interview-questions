---
title: PwC GenAI loop: is it retrieval, the prompt, or the model breaking production answers?
group: AI Engineering
order: 172
---
# PwC GenAI loop: is it retrieval, the prompt, or the model breaking production answers?

> Category: RAG debugging / failure isolation · Difficulty: hard · Company: PwC · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your production RAG assistant has started giving inaccurate answers, although nothing was intentionally changed. Walk through how you would isolate whether the failure sits in retrieval, in the prompt/context assembly, or in the model itself, how you would fix the layer you find, and how you would explain the fix to a non-technical stakeholder.

## Angle

Author-reported PwC GenAI Engineer loop (assessment, technical and technical-plus-managerial rounds); company attribution is the author's claim. Tests layer isolation with evidence, not a list of RAG components.

## Model solution — key points

- Freeze evidence before changing anything: sample failing production traces with the exact query, retrieved chunk IDs and scores, assembled prompt, model/version, parameters and output, plus timestamps so you can correlate the onset with deploys, index rebuilds, document updates or provider model changes.
- Test retrieval in isolation: for each failing query, check whether a chunk containing the correct answer exists in the corpus at all, whether it appears in a wide candidate set (say top-50/100), and whether it survives into the final top-k actually sent to the model. Absent from corpus is an ingestion/coverage bug; in top-100 but not top-k is ranking/chunking; in final context but unused points downstream.
- Test generation in isolation with an oracle experiment: hand the model only the known-correct chunk and the same question. If it now answers correctly, generation is largely innocent and retrieval/context is guilty; if it still fails, suspect prompt instructions, conflicting context, model/version drift or decoding settings.
- Inspect context assembly, the layer candidates forget: chunk truncation, ordering (relevant chunk buried mid-context), duplicated or stale chunks crowding out the right one, metadata/citation instructions consuming budget, and system-prompt changes that quietly altered refusal or formatting behaviour.
- Quantify per layer on a labelled set rather than anecdotes: recall@k and MRR for retrieval, faithfulness/groundedness and answer correctness for generation, and slice results by query type, document source and date so a regression in one corpus segment is not averaged away.
- Fix the proven layer only: re-chunk or add hybrid search/reranking for ranking failures, repair ingestion/freshness for coverage failures, tighten grounding and abstention instructions for generation failures; changing the model first destroys your ability to attribute the improvement.
- Guard against recurrence: add per-stage logging and alerts (retrieval score distribution, empty-retrieval rate, faithfulness sampling), a regression set built from these production failures run in CI on prompt/index/model changes, and a rollback path for index and prompt versions.
- Explain it to a stakeholder in outcome language: what users saw, which layer caused it in one plain sentence (for example, 'the right policy page stopped being found after the document update'), what changed, and how you will know within a day if it recurs.

## Worked example

Suppose 40 sampled failures: the correct chunk is in the final context for 31, in top-100 but cut before top-5 for 6, and missing from the corpus for 3. The oracle test passes on 29 of the 31 in-context cases when only the correct chunk is supplied. Conclusion: ranking is a minor issue; the dominant fault is context dilution/conflict, so you trim to fewer, reranked chunks with score thresholds and dedupe near-identical chunks, then re-measure faithfulness on the same 40 plus a held-out set before shipping.

## Alternates — when each wins

- **Instrumentation-first answer** — Use when the interviewer pushes on 'nothing changed': lead with trace diffing across the regression boundary before any component changes.
- **Stakeholder-communication answer** — Use in the managerial round: same diagnosis, but framed as user impact, blast radius, fix, and detection time.

## Common traps

- Jumping straight to a bigger model or fine-tuning before isolating the layer.
- Reporting only end-to-end answer accuracy, which cannot localise the fault.
- Testing on hand-picked queries instead of sampled production failures.
- Ignoring silent changes: provider model updates, index rebuilds, document edits, prompt edits.
- Fixing three layers at once and then being unable to say what worked.

## Follow-ups

- **The correct chunk is retrieved but ranked 12th and only top-5 reaches the model. What do you change first?** — Two-stage retrieval: widen candidate recall cheaply (hybrid dense+BM25, larger k), then cross-encoder rerank to the final few; check chunk granularity and query rewriting before raising final k, which adds cost and distraction.
- **How do you evaluate LLM response quality when there is no single correct answer?** — Rubric-based grading (groundedness, completeness, citation accuracy) with an LLM judge calibrated against human labels, plus deterministic checks for format/citations and a human-reviewed sample of disagreements.
- **Users say answers got worse but your offline eval still scores the same. What differs?** — Distribution shift: production queries/documents drifted from the eval set, or a corpus/index/prompt change is not reflected offline. Compare live query mix and retrieval scores against the eval set and rebuild the set from recent traces.
- **When would you fine-tune instead of fixing retrieval or prompting?** — When the failure is behavioural (tone, format, task style) with stable knowledge, not when facts are missing or stale; fine-tuning does not reliably inject updatable facts or citations.
- **How do you make the agentic version of this app more reliable?** — Constrain autonomy: typed tool contracts, step/time/cost budgets, validation between steps, retries with idempotency, human approval for irreversible actions, and trajectory-level evals rather than only final-answer checks.
- **A stakeholder asks why you cannot just guarantee zero wrong answers. What do you say?** — Offer a risk budget instead: measured error rate by category, abstention/escalation for low-confidence cases, citations for verifiability, and monitoring with rollback triggers; a guarantee would require refusing far more queries.

## Closing (60–90 seconds)

I would not guess which layer broke; I would prove it with traces and an oracle test, fix only that layer, and leave behind per-stage monitoring so the next regression is localised in minutes, not days.

## Source

Paraphrased from: Chandra Sekhar — LinkedIn — [source post](https://www.linkedin.com/posts/v-chandra-sekhar_pwc-genai-rag-activity-7538426364677427200-VWxg)
