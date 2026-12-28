---
title: Calibrate an LLM judge before trusting it in production
group: AI Engineering
order: 205
---
# Calibrate an LLM judge before trusting it in production

> Category: LLM-as-judge / evaluation · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your team wants to replace slow human grading with an LLM judge for launch decisions. Design the calibration process: dataset, rubric, agreement metrics, acceptance bar, and ongoing monitoring once the judge is live.

## Angle

Anyone can prompt a model to score outputs. The tested skill is treating the judge as a measurement instrument that must be validated against human judgement, with known error rates per slice, before its scores are allowed to gate anything.

## Model solution — key points

- **Start with the decision the judge will gate.** Calibration targets depend on stakes: trend monitoring tolerates more error than blocking a launch or auto-approving customer-facing answers. Write down the decision, the cost of a false pass versus a false fail, and which slices (safety, money, regulated content) never rely on the judge alone.
- **Build a human-labelled calibration set that looks like production.** Sample real inputs across intents, difficulty, languages and known failure modes — including borderline and adversarial cases, not just clean head traffic. A few hundred well-chosen, stratified cases beat thousands of easy ones. Keep it disjoint from any set used to tune prompts, and version it.
- **Label with a rubric humans can apply consistently.** Prefer binary or few-level criteria per dimension ("every claim supported by cited source: yes/no") over 1–10 quality scores. Give per-level definitions and worked pass/fail examples, double-label a subset, and measure human–human agreement first — if humans cannot agree with each other, the rubric, not the judge, is the first thing to fix.
- **Run the judge exactly as it will run in production.** Same prompt, rubric, temperature (typically 0), pinned model version, structured output with reasoning before the verdict where that helps, and randomised presentation order for pairwise setups. Calibration under different conditions than production validates a judge you are not shipping.
- **Measure agreement with the right statistics.** Raw agreement plus Cohen's kappa for binary/categorical verdicts (kappa corrects for chance agreement when classes are imbalanced); Spearman correlation or mean absolute error for ordinal scores; and, most decision-relevant, false-pass and false-fail rates per slice. A judge with 85% overall agreement that false-passes half of safety failures is not calibrated for gating.
- **Analyse disagreements, not just the headline number.** Read every judge–human disagreement in the calibration set and classify: rubric ambiguity, human error, judge bias (verbosity, position, self-preference, sycophancy), or genuinely borderline. Fix rubric wording and examples first, then judge prompt, then consider a different judge model family from the generator.
- **Set an acceptance bar before seeing results.** For example: kappa at or above a chosen threshold overall and on each critical slice, false-pass rate below a chosen ceiling on high-stakes slices. If the bar is not met, the judge stays advisory. Deciding the bar after seeing the score is how uncalibrated judges get promoted.
- **Monitor drift continuously after launch.** Weekly human re-sampling of judged production cases, agreement tracked as a production metric with alerts, and automatic re-calibration triggers: judge model version change, rubric change, new product surface or failure class, agreement slipping below the floor. Pin the judge version; a silent provider upgrade is an instrument change.
- **Keep humans in the loop where the judge is weakest.** Route low-confidence, judge-disagreement (if using multiple judges) and high-stakes cases to human review. Calibration tells you exactly which slices those are — use that map rather than reviewing uniformly.
- **Record everything for reproducibility.** Judge model and version, prompt and rubric version, calibration set version, agreement results and date, stored with every score. A score you cannot reproduce or attribute to an instrument version cannot be compared across time.

## Worked example

Hypothetical worked example (illustrative numbers only): a team calibrates a judge for support-answer quality on 400 stratified production cases, double-labelled by trained reviewers with 88% human–human agreement. First judge run: 79% agreement with human majority, kappa 0.58; disagreement analysis shows the judge passes long answers humans fail for unsupported claims, and 1–10 scoring is noisy in the middle range. Fixes: split into three binary criteria (supported claims, completeness, tone), add borderline examples, require claim-by-claim checking before verdict. Second run: 87% agreement, kappa 0.74, false-pass rate on the policy slice 3% versus a pre-set ceiling of 5%. The judge is approved for gating routine slices, policy answers still get human review, and weekly audit sampling of 100 cases tracks agreement with an alert below 82%.

## Alternates — when each wins

- **Pairwise judging instead of pointwise scoring** — Wins for comparing two versions (prompt A versus B), where relative judgement is more reliable than absolute scores; calibrate on human pairwise preferences with order randomisation.
- **Multiple-judge jury with disagreement routing** — Wins when error cost is high and budget allows; disagreement between model families is a strong signal to escalate to humans.
- **Deterministic graders where possible** — Win for schema, exact values, tool-call validity and policy keywords: exact, cheap and bias-free; reserve the judge for genuinely semantic criteria.

## Common traps

- Calibrating on clean demo cases that never resemble production failures.
- Reporting raw agreement only, hiding chance agreement and slice-level false passes.
- Using 1–10 scores with no per-level definitions, then averaging noise.
- Same model family judging its own outputs with no bias checks.
- One-time calibration, then silent judge upgrades and rubric drift forever.

## Follow-ups

- **Humans only agree with each other 75%. What now?** — Pointer: the rubric or task definition is ambiguous; tighten criteria, add examples, adjudicate disagreements — do not calibrate a judge to noise.
- **Kappa is low but raw agreement is 92%. Which do you trust?** — Pointer: check class imbalance; with rare failures kappa punishes heavily — report false-pass rate on the rare class, which is what the decision needs.
- **How often do you re-calibrate?** — Pointer: on triggers (model, rubric, surface change) plus a rolling audit sample; cadence scales with stakes and drift rate.
- **Judge and generator must be the same model for cost reasons. Mitigations?** — Pointer: stricter rubric, claim-level checking, bias probes with length/order perturbations, higher human audit rate on critical slices.
- **What do you do when agreement degrades in production?** — Pointer: judge authority is revoked to advisory, human review expands, root-cause before re-promotion — pre-commit this rule.
- **Can synthetic cases expand the calibration set?** — Pointer: yes for coverage of rare failure modes, labelled by humans; synthetic cases supplement real distribution, never replace it.

## Closing (60–90 seconds)

"I would treat the judge as a measurement instrument, not an oracle. Start from the decision it gates and the cost of a false pass, build a stratified human-labelled set that resembles production including borderline cases, and write a binary rubric humans can apply consistently — measuring human–human agreement first. Run the judge exactly as production will, pinned version and all, and report kappa plus false-pass and false-fail rates per slice against a bar set before seeing results. Read every disagreement and fix the rubric before blaming the model. After launch, weekly human audits track agreement, and drift or a version change automatically revokes gating authority until re-calibrated."

## Source

Paraphrased from: Dhruw Gupta — LinkedIn — [source post](https://www.linkedin.com/posts/dhruw-gupta-b1251116_llmasajudge-generativeai-mlflow-activity-7514723630891618304-JiA_) and Kalash Jindal — LinkedIn — [source post](https://www.linkedin.com/posts/kalashjindal_rag-llm-genai-activity-7526636806285443072-TXGg) — practice-style study posts on judge calibration; the solution above is original.
