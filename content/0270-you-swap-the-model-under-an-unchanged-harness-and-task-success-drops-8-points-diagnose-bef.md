---
title: 'You swap the model under an unchanged harness and task success drops 8 points: diagnose before blaming the model'
group: AI Engineering
order: 270
---
# You swap the model under an unchanged harness and task success drops 8 points: diagnose before blaming the model

> Category: Agent harness / model portability · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

Your agent harness — instructions, skills, tools, compaction, permissions, loop limits — is unchanged. You swap only the underlying model for a newer, cheaper one that benchmarks better, and end-to-end task success on your golden set drops 8 points. Leadership wants to roll back and declare the new model worse. Walk through your diagnosis: what in the harness was secretly co-designed with the old model, how you prove each suspect from traces, what you re-tune versus what you refuse to touch, and the eval gate you would require before any future swap is called 'portable'.

## Angle

the harness was co-designed with the old model, so a swap is a re-tuning project with an eval gate, not a config change

## Model solution — key points

- Reframe first: 'unchanged harness' is the suspect, not the control. Leading harnesses are model co-designs — tool-call formats a model was post-trained on, compaction thresholds sized to one window, skill descriptions tuned until one model's router fired, stop behaviour calibrated to one model's verbosity. Swapping the model while freezing all of that measures harness-model fit, not model quality. The seed claim itself is hedged ('without necessarily rebuilding'); treat portability as a hypothesis to test, never a premise.
- Freeze and slice before touching anything: same golden set, same harness version, both models; slice the 8-point drop by task type, length, tool count and failure class. A uniform drop suggests capability; a concentrated drop (long tasks, multi-tool tasks, one skill family) points at a harness coupling. Check sample size and confidence intervals — 8 points on 50 tasks may be noise, on 500 it is a signal. Pre-commit the gate delta before re-tuning so you cannot rationalise afterwards.
- Suspect 1, tool-call format and parallelism: diff traces for malformed arguments, schema drift, single-vs-parallel call patterns, and retry counts. A model post-trained on a different patch/edit format or stricter JSON dialect can burn turns on format errors the old model never made. Fix at the adapter layer (format translation, argument validation with repair) rather than rewriting tools, and count format-error rate as a first-class swap metric.
- Suspect 2, compaction and context economics: a different window size and tokenizer change when compaction fires and what the summariser keeps. Thresholds tuned for the old model may now compact too early (dropping constraints) or too late (context rot). Measure compaction frequency, summary fidelity on constraint-preservation probes, and success sliced by task length; re-tune thresholds to the new window instead of inheriting absolute token numbers.
- Suspect 3, skill triggering and instruction salience: skill descriptions are routing prompts tuned against one model's matching behaviour; a new model may under-trigger (skill never loads — one author-cited eval reported 56% non-invocation on a narrow task, unverified) or over-trigger. Log skill-load rate per task family for both models, and check whether always-on instruction files are being followed or diluted differently. Re-tune descriptions, not skill bodies, first.
- Suspect 4, stop and no-progress behaviour: loop limits, no-tool-call termination and stuck detection were calibrated to the old model's step economy. A terser model may stop early with partial work; a more verbose one may loop past budget. Compare turns-to-complete, early-stop rate and budget-exhaustion rate; a loop that 'completes' is not a loop that succeeded. Adjust stop criteria to outcome checks (tests pass, artifact exists) rather than model mannerisms.
- Suspect 5, compensating scaffolding: prompts often contain workarounds for the old model's weaknesses — emphatic formatting rules, few-shot patches, retry nudges. Under the new model these are dead weight at best and actively harmful at worst (over-constraint, wasted context). Ablate scaffolding blocks one at a time on the golden set; keep only what still earns its tokens. This is also where swap cost hides: deleting scaffolding is engineering time the 'free swap' claim ignores.
- Close with the swap regression protocol as the deliverable: freeze harness and eval set; shadow-replay live traffic with side effects sandboxed; measure success, cost per successful task, interventions and format/stop/compaction anomalies sliced by task type; re-tune only model-coupled knobs (adapter, thresholds, descriptions, stop rules); gate on the pre-committed delta with rollback to the prior model-plus-knobs bundle. Report portability honestly as 'swapped with N engineer-days of re-tuning and X-point residual delta', not 'plug and play'.

## Diagram

```text
Frozen harness + golden set, both models
        |
        v
Slice delta by task / length / failure class
        |
        v
Trace diff: format, compaction, triggers, stop
        |
        v
Re-tune coupled knobs -> gate -> promote/rollback
```

## Worked example

Hypothetical numbers, labelled as such: golden set 400 tasks; old model 81% success, new model 73% under the frozen harness. Slicing shows short single-tool tasks flat (88% vs 87%), but long multi-tool tasks fall 74% to 58%. Trace diff: format-error retries triple on patch-style edits; compaction fires at the inherited 120k threshold although the new window is larger, summarising away constraints mid-task; one skill family's load rate falls from 92% to 61%. Re-tuning only model-coupled knobs — edit-format adapter, compaction threshold scaled to the new window, two skill descriptions rewritten, one obsolete scaffolding block removed — recovers success to 80% at 30% lower cost per successful task, inside the pre-committed 2-point gate. Verdict reported to leadership: not plug-and-play, not 'model is worse' — a 3-engineer-day re-tune with a measured residual delta, and the protocol above becomes mandatory for every future swap.

## Alternates

- **Freeze the harness and accept the drop for cost.** Wins only if the 8 points concentrate in low-value tasks and cost per successful task still improves with guardrails on the affected slices; loses when the drop hides in long, high-value tasks, which slicing usually reveals.
- **Fork the harness per model.** Wins when two models serve genuinely different workloads long-term and each co-design is worth maintaining; loses as a default because every instruction, skill and eval change must be made twice and portability quietly dies.

## Traps

- Declaring the new model worse from a frozen-harness result: you measured co-design fit, and the benchmark that sold the swap measured something else again.
- Re-tuning prompts ad hoc until the golden set recovers, with no pre-committed gate — that is overfitting the eval set and calling it portability.
- Checking only final success while format retries, compaction timing and skill-load rates silently shift underneath.
- Inheriting absolute token thresholds (compaction, budgets) across models with different windows and tokenizers.
- Quoting author-cited swap benchmarks from social posts as evidence; replicate on your harness or label unverified.

## Follow-ups

**1. Leadership still wants rollback today. What do you ship instead?**
Rollback the default route, keep the candidate in shadow replay, and time-box the diagnosis: sliced failure classes and trace diffs within days, re-tune estimate, gate criteria. Rollback is a routing decision, not a verdict on the model.

**2. How do you separate model capability from harness fit cleanly?**
Two-by-two: both models under the frozen harness and under a minimally re-tuned harness, same eval set. The frozen column measures fit, the re-tuned column approximates capability-in-your-system; report both.

**3. Which harness layers are genuinely portable?**
Instructions, skill bodies, eval sets, traces and permission policy mostly travel; tool formats, compaction thresholds, trigger descriptions, stop calibration and compensating scaffolding are model-coupled. Portability claims should name layers.

**4. The new model is cheaper per token but needs more turns. Ship?**
Judge cost per successful task including retries, interventions and latency, sliced by task type — not price per token. A cheaper model that doubles turns or human escalations can cost more where it matters.

**5. How often should you run swap drills if you are not swapping?**
On every model deprecation notice and at least per major release cycle: a shadow swap against one alternate model keeps the exit ramp real and prices lock-in before a vendor forces the question.

**6. What do you log permanently to make the next swap cheap?**
Per-request model+harness-knob bundle version, skill-load events, compaction events, format-error counts, stop reason and outcome — so the next diagnosis is a query, not an archaeology project.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Diagnosis: co-design fit vs model quality, sliced delta | 25 |
| Trace-diff evidence (format/compaction/triggers/stop) | 25 |
| Re-tune scope: coupled knobs only, scaffolding ablation | 20 |
| Swap regression protocol + pre-committed gate | 20 |
| Cost-per-success + communication | 10 |

## Closing

The headline is that an unchanged harness is not a neutral control — it is a co-design with the old model, so an eight-point drop after a swap measures fit before it measures quality. My diagnosis slices the drop by task type and length, then diffs traces for the usual couplings: tool-call format and parallelism, compaction thresholds inherited from a different window, skill descriptions that no longer trigger, stop behaviour calibrated to another model's step economy, and scaffolding that compensated for weaknesses the new model does not have. I re-tune only those model-coupled knobs, ablate dead scaffolding, and judge on cost per successful task, not price per token. The durable deliverable is a swap regression protocol: frozen eval set, shadow replay, pre-committed gate delta, rollback bundle. Portability then gets reported honestly — swapped with this much re-tuning and this residual delta — instead of promised as plug and play.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Prince Goutam, LinkedIn post 2026-12-24 (seed: 10-component agent system; hedged claim the model can swap while the harness remains), with the counter-argument from handle quandang13, 2026-04-17 (harnesses are model co-designs; display name unverified) and Brij Pandey, 2026-05-26. No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dXjWMdHW
