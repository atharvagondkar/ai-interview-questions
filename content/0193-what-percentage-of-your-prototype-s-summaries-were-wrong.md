---
title: What percentage of your prototype's summaries were wrong?
group: AI Product Manager
order: 193
---
# What percentage of your prototype's summaries were wrong?

> Category: Evals · Difficulty: medium · Company: Not named in source (author's own AI PM interview) · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You brought a working AI prototype to an interview and the hiring manager asks what share of its outputs were wrong. You never measured it. What should you have done, and how do you answer now?

## Angle

A prototype without an error rate is a demo, not a product: the honest answer plus a measurement plan beats a fabricated number.

## Model solution — key points

- Answer honestly: state you did not measure it, what you did observe qualitatively, and exactly how you would measure it this week — never invent a percentage.
- Define 'wrong' for summaries: factual error, omission of key point, unsupported addition, wrong tone/audience — graded by severity, not binary.
- Build a small golden set from real inputs (50–200 cases) with human-written reference summaries or rubric scores, including edge cases.
- Combine graders: automated checks (coverage of key entities, length, format), LLM-as-judge calibrated against human labels, and human review for the riskiest slice.
- Report error rate with confidence intervals and slices (document type, length, language), plus the failure examples that changed your design.
- Wire evals into iteration: re-run on every prompt/model change, track regressions, and log production failures back into the set.
- Connect quality to product decisions: abstain/flag low-confidence summaries, show sources, and set the bar for expanding scope.

## Worked example

Illustrative recovery answer: 'I didn't measure it, which was the gap. Since then I labelled 80 real documents; 11% had a material omission and 4% an unsupported claim, mostly on long multi-topic docs — so I added section-wise summarisation and a source-coverage check.' (Numbers illustrative, not the author's.)

## Alternates — when each wins

- **Human-in-the-loop launch** — Ship summaries as editable drafts while evals mature; autonomy is earned.
- **Extractive fallback** — When abstractive error is too high, quote-and-link extraction trades elegance for faithfulness.

## Common traps

- Fabricating a plausible-sounding error rate under pressure.
- Reporting only average quality with no severity or slice breakdown.
- Using an LLM judge with no human calibration.
- Treating the prototype's happy-path demos as evidence of quality.

## Follow-ups

- **How small can the golden set be?** — Start with dozens of real cases covering top failure modes; grow from production failures — representativeness beats raw size early.
- **Summaries have no single right answer — grade how?** — Rubric-based scoring (accuracy, coverage, concision, tone) with anchored examples and inter-rater checks.
- **What error rate is acceptable to ship?** — Depends on use: internal draft vs customer-facing record; tie to review workflow and harm.
- **How do you catch silent regressions after a model update?** — Frozen regression set in CI, canary traffic, and drift alerts on edit/override rates.
- **Observability at 2AM: which step failed?** — Trace retrieval, prompt, model and post-processing per request so failures are attributable.
- **What guardrail matters most for summaries?** — Grounding: every claim traceable to source text, with unsupported-claim detection and abstention.

## Closing (60–90 seconds)

The right answer is honesty plus a system: define wrong, measure it on real cases by severity and slice, and let that error rate drive scope, guardrails and launch decisions.

## Source

Paraphrased from: Ashutosh Singh (LinkedIn post reporting his own AI PM interview experience; paraphrased) — [source post](https://www.linkedin.com/posts/singhashutosh05_i-brought-a-working-prototype-to-an-ai-pm-activity-7487514642039304192-ML_t)
