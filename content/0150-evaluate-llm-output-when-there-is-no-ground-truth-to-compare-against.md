---
title: Evaluate LLM output when there is no ground truth to compare against
group: AI Engineering
order: 150
---
# Evaluate LLM output when there is no ground truth to compare against

> Category: Evals / no ground truth · Difficulty: hard · Company: Not named in source · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your GenAI feature produces open-ended output with no single correct answer and no labelled dataset. Design an evaluation suite that lets you ship changes confidently, combining proxy metrics, LLM-as-judge and human review without fooling yourself.

## Angle

Interviewer-perspective series post (author claims hundreds of candidates); curated, company unnamed. Tests eval design under missing labels.

## Model solution — key points

- Define 'good' before measuring: decompose quality into checkable dimensions (groundedness to sources, completeness, tone, format, safety, usefulness) with a rubric per dimension, because a single score hides which failure you introduced.
- Build a small golden set anyway: 100-300 representative inputs from real usage plus edge and adversarial cases, with human-written or human-approved reference judgements; 'no ground truth' usually means no perfect labels, not no labels at all.
- Use deterministic proxy checks where possible: schema/format validity, citation presence and resolvability, length bounds, refusal correctness on out-of-scope inputs, and retrieval metrics when sources exist; these are cheap, stable regression signals.
- Deploy LLM-as-judge with calibration, not faith: judge against the rubric with reference examples, measure agreement with human labels on a held-out slice, check position/verbosity biases, and re-calibrate whenever the judge model or rubric changes.
- Keep humans in the loop where it counts: expert review of judge disagreements, high-stakes categories and a rotating random sample, with inter-rater agreement tracked so rubric ambiguity is fixed rather than averaged over.
- Add behavioural and outcome signals post-launch: acceptance/edit rates, escalation, task completion and user feedback, interpreted carefully because they conflate quality with UX and traffic mix.
- Run evals like regression tests: every prompt, model or retrieval change runs the suite, results are compared per dimension and per slice, and shipping requires no material regression on safety/groundedness even if average score rises.
- Report uncertainty honestly: sample sizes, judge-human agreement and known blind spots accompany every quality claim, so stakeholders do not mistake a proxy score for truth.

## Worked example

A summarisation feature: rubric dimensions are faithfulness, coverage of key points, and conciseness. Deterministic checks verify citations resolve; an LLM judge scores faithfulness/coverage and agrees with human labels on 86% of a calibration slice; humans review all judge-flagged unfaithful cases plus a 5% sample. A prompt change that lifts coverage but drops faithfulness below the gate is blocked despite a higher average.

## Alternates — when each wins

- **Pairwise preference evaluation** — Use when absolute rubric scores are noisy: judges/humans pick the better of two outputs, with ties allowed and position randomised.
- **Outcome-only evaluation** — Use when downstream results are observable (resolution, conversion): optimise outcomes with guardrail metrics for quality and safety.

## Common traps

- One aggregate score with no per-dimension or per-slice breakdown.
- Uncalibrated LLM judge trusted because it sounds rigorous.
- Only happy-path examples; no adversarial, edge or unanswerable cases.
- Optimising the proxy until it diverges from user value (Goodhart).
- No regression discipline: evals run once for launch, never on changes.

## Follow-ups

- **Your RAG system returns irrelevant chunks. How do you debug it?** — Separate corpus coverage, chunking, embedding and ranking failures with recall@k on labelled queries; fix the proven stage, then re-measure end answers.
- **How do you reduce hallucination in production beyond evaluation?** — Grounding with citations, thresholds and abstention, constrained generation, verification passes and human escalation for high-stakes categories.
- **Fine-tuning versus prompt engineering for quality: how do you decide?** — Prompt first for behaviour you can specify; fine-tune when consistent style/format at scale justifies data and serving cost, proven on the same eval suite.
- **How does data drift show up in an LLM pipeline?** — Input mix, document corpus and user behaviour shift; monitor retrieval scores, refusal rates and sampled quality over time, refresh golden sets from recent traffic.
- **How large must the golden set be to detect a real regression?** — Size from the effect you must detect and variance per dimension; paired comparisons on the same inputs need far fewer samples than independent averages.
- **When do benchmarks help and when do they mislead?** — Useful for model screening; misleading for product decisions because your distribution, rubric and failure costs differ, so product evals decide shipping.

## Closing (60–90 seconds)

No ground truth does not mean no measurement: decompose quality, calibrate judges against humans, keep deterministic checks, and gate every change on the suite.

## Source

Paraphrased from: Ekta Shah — LinkedIn — [source post](https://www.linkedin.com/posts/ekta-shah30_genai-aiinterviews-datascience-activity-7460194998597287936-ldsI)
