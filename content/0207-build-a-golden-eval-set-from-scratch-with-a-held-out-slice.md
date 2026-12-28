---
title: Build a golden eval set from scratch with a held-out slice
group: AI Engineering
order: 207
---
# Build a golden eval set from scratch with a held-out slice

> Category: Evaluation datasets · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your AI feature has no evaluation set — quality is judged by demos and gut feel. Build a golden eval set from scratch: sourcing cases, labelling, slicing, sizing, and a held-out portion that stays honest. How do you keep it useful six months later?

## Angle

The interviewer is checking whether you treat the eval set as a measurement instrument with sampling, labelling quality and leakage control — or as a folder of favourite examples that the team gradually overfits until scores mean nothing.

## Model solution — key points

- **Define what the set must decide before collecting anything.** Which launches it gates, which slices carry harm (safety, money, regulated answers, key user segments), and what size of regression it must detect. Those decisions drive sampling, slice sizes and labelling depth; a set built without them is a scrapbook.
- **Source cases from reality first.** Production logs and support tickets (privacy-reviewed, deduplicated), real user phrasing including typos and multi-intent queries, plus failure cases from incidents and manual QA. Synthetic cases then fill coverage gaps — rare intents, adversarial phrasing, unanswerable questions, multi-hop reasoning — but synthetic distribution must not swamp the real one.
- **Stratify deliberately, and oversample where harm concentrates.** Slices by intent, difficulty, language, user segment and risk class, with edge and adversarial slices larger than their traffic share because that is where regressions hide. Report per-slice scores with per-slice bars; an average over a stratified set is a summary, never the decision.
- **Label with a rubric, examples and agreement checks.** Each case gets expected behaviour: gold answer or required points, acceptable variations, and explicit fail conditions (unsupported claim, wrong refusal, missing step). Double-label a subset, measure inter-rater agreement, adjudicate disagreements into rubric clarifications. Unlabelled "looks fine" cases cannot gate anything.
- **Include the negative space.** Unanswerable questions where the correct behaviour is abstention or escalation, out-of-scope requests, ambiguous inputs needing clarification, and should-not-act cases for agents. A set containing only answerable happy paths trains the team to reward confident answering.
- **Split tuning from held-out, and enforce the boundary.** A development slice the team may inspect freely while iterating on prompts and retrieval; a held-out slice used only for launch decisions, never for debugging individual failures. Access control and process discipline matter: the moment engineers read held-out failures and patch prompts to them, it becomes a second tuning set and scores inflate silently.
- **Size for the decisions, with statistics stated.** Estimating a pass rate near 85% to ±3 points needs roughly 550 cases (standard error sqrt(p(1-p)/n)); per-slice bars need enough cases per slice or the bars are theatre. Paired comparison on identical cases detects changes with far fewer cases than independent samples — design runs as paired wherever possible, and report intervals beside every headline.
- **Version everything and freeze per decision.** Dataset version, labelling rubric version, judge version and system version recorded with every run; content-addressed digests so "the eval set" always refers to an exact artefact. Launch decisions cite the version they were made on.
- **Refresh from production on a cadence, with rotation.** Mine corrections, escalations and thumbs-down into candidate cases monthly; retire cases that no longer reflect the product; rotate held-out material so it cannot be memorised by process. Track the set's age and slice coverage like a production metric.
- **Guard privacy and leakage.** PII scrubbing, access limits, and care that golden cases do not leak into training or prompt examples. If cases must be shared for labelling, share the minimum, logged.

## Worked example

Hypothetical worked example (illustrative numbers only): a document-QA feature builds a 900-case set: 450 from production logs stratified by intent, 150 from support escalations and known failures, 150 synthetic edge cases (unanswerable, multi-hop, conflicting documents), 150 adversarial (injection in documents, out-of-scope). Labelling uses required-points rubrics; double-labelling 200 cases gives 89% agreement after one rubric revision. Split: 600 development, 300 held-out, with the held-out slice containing proportionally more high-risk cases. A prompt change lifts development pass rate 84% → 89% but held-out only 83% → 84% with an interval spanning zero — the team has been tuning to the development slice. Decision: no launch claim yet; the honest gain is unproven, and the next iteration must generalise rather than patch visible failures.

## Alternates — when each wins

- **Small, deep, expert-labelled set** — Wins early or in high-stakes domains where labelling is expensive: 100–200 impeccable cases with clear rubrics beat 2,000 noisy ones.
- **Large auto-labelled set with human audit** — Wins for regression detection at scale once a calibrated judge exists; humans audit samples and own the rubric.
- **Production-traffic shadow evaluation** — Wins for distribution fidelity once live: score sampled real traffic continuously, complementing rather than replacing the curated golden set.

## Common traps

- Demo cases chosen because the system already handles them.
- No held-out slice, so prompt tuning quietly overfits the measurement.
- Only happy-path answerable questions; no abstention or adversarial cases.
- One average score, no per-slice bars or intervals.
- Build once, never refresh — the set fossilises while production moves.

## Follow-ups

- **How many cases before results are statistically meaningful?** — Pointer: depends on the effect size and slice; use standard-error maths, paired designs, and state intervals instead of a magic number.
- **Labelling budget is tiny. What do you cut?** — Pointer: cut breadth, not rubric quality; fewer intents covered impeccably, expand later — and say which decisions the set cannot yet gate.
- **Engineers keep asking to see held-out failures. Response?** — Pointer: aggregate failure classes yes, individual cases no; rotate held-out material and promote retired cases to development.
- **How do you label cases with several acceptable answers?** — Pointer: required-points and fail-condition rubrics rather than exact-match gold text; judge against criteria, calibrated on humans.
- **Synthetic cases dominate because they are cheap. Risk?** — Pointer: you measure performance on imagined distribution; cap synthetic share and weight reporting toward real cases.
- **When do you retire a case?** — Pointer: product behaviour intentionally changed, source document superseded, or case leaked into tuning — version the change and note score discontinuities.

## Closing (60–90 seconds)

"Building a golden set is building a measurement instrument. Start from the decisions it must gate, source cases from real production failures and phrasing, stratify by intent and risk with edge, adversarial and unanswerable slices oversampled, and label against required-points rubrics with measured inter-rater agreement. Split a development slice for iteration from a held-out slice reserved for launch decisions, and defend that boundary — it is the only protection against tuning to the test. Size slices so bars are statistically meaningful, version everything, and refresh from production on a cadence. A golden set the team can overfit, or that fossilises, produces rising scores and falling trust."

## Source

Paraphrased from: Kunal Keshav — LinkedIn — [source post](https://www.linkedin.com/posts/kunalkeshav_rag-aiengineering-llm-activity-7526856752131371008-gFDe) — practice-style interview question on evaluating RAG with a golden set and held-out slice; the solution above is original.
