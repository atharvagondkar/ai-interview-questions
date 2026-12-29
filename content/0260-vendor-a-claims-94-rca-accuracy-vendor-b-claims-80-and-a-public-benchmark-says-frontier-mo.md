---
title: 'Vendor A claims 94% RCA accuracy, Vendor B claims 80%, and a public benchmark says frontier models score 25%. Reconcile these numbers for a buying decision.'
group: AI Product Manager
order: 260
---
# Vendor A claims 94% RCA accuracy, Vendor B claims 80%, and a public benchmark says frontier models score 25%. Reconcile these numbers for a buying decision.

> Category: Incident-agent product / build-vs-buy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You are the PM evaluating incident-agent vendors. Vendor A claims 94% root-cause accuracy, Vendor B (an in-house-style deployment) reports about 80% live, and a public benchmark reports the best frontier model at about 25% on medium RCA tasks, dropping to about 10% on hard tasks with vague prompts. Leadership asks who is lying and which to buy. Reconcile the numbers, specify the diligence you would run, and make the buying recommendation framework.

## Angle

The strong answer says probably nobody is lying: the denominators differ. Task definition, ground-truth provenance, alert specificity, isolated vs concurrent incidents, diagnosis vs remediation, lab vs live and cost per investigation explain the spread. The PM move is to stop comparing claims and start comparing systems on your own replay set, with contract terms that keep memory and evaluation assets yours.

## Model solution — key points

- Decompose every claim's denominator: alert population and severity mix, ground truth source (votes, postmortems, outcome monitor, benchmark labels), diagnosis-only vs diagnosis-plus-fix, prompt specificity (precise alert vs 'site issues'), isolated vs concurrent incidents, lab vs live production.
- Place each number: 94%-style claims are typically vendor-reported on chosen deployments or narrow tasks; about 80% live with a published playbook and downvote truth set (Khoj.AI pattern) is a different, more auditable claim; about 25% benchmark accuracy reflects vague prompts, noisy telemetry, expert-validated truth and no environment-specific memory — a floor for generic models, not a ceiling for a tuned system.
- Interrogate the silent terms: abstention rate, false-hypothesis rate, coverage of alert types, cost per investigation and per correct diagnosis, time-to-first-hypothesis, and whether remediation is scored at all. A system can raise accuracy by abstaining or by only handling easy alerts.
- Run diligence on your denominator: replay set of your past incidents with confirmed causes, clock pinned, decoys included; both vendors and an internal prototype scored identically; vague-alert and concurrent-incident slices reported; reference customers asked about redo rate, not satisfaction.
- Contract for the compounding assets: memory and eval data portability, catalogue/change-data ownership, accuracy reporting with denominators in writing, exit terms that do not strand your incident corpus. Price on cost per correct-and-used investigation, not seats or investigations run.
- Decide with a kill criterion: pilot with pre-registered replay and live trust thresholds (redo rate, start-from-hypothesis, false-hypothesis rate); insource or switch if the vendor cannot beat the internal baseline after memory accumulates.

## Diagram

```text
Claims: 94% vs 80% vs 25%
        |
        v
Decompose denominators and task definitions
        |
        v
Replay all candidates on your incidents
        |
        v
Trust metrics in pilot: redo, false-hypothesis
        |
        v
Contract: memory/eval portability
        |
        v
Buy, build or hybrid with kill criterion
```

## Worked example

Hypothetical worked example (illustrative numbers only). Diligence finds Vendor A's 94% was measured on single-service alerts with precise symptoms, diagnosis-only, excluding abstentions, in a customer deployment unlike yours. Vendor B's 80% is live, all severities, downvote-and-postmortem truth, diagnosis-only. The benchmark's 25% uses vague prompts, concurrent noise and no memory. On your 150-incident replay set, A scores 63% diagnosis and 41% diagnosis-plus-fix at high cost per investigation; B scores 71% and 52%; a six-week internal prototype scores 66% and 45%, with misses concentrated in catalogue gaps both vendors also suffer. Recommendation: pilot B, fund catalogue hygiene, keep memory/eval portable, revisit insourcing in two quarters. Nobody lied; the claims were simply never about your incidents, and the replay set — an asset you now own — made the decision legible.

The quantitative spine to state out loud is:

$$\text{comparable accuracy}=\frac{\text{correct}}{\text{gradeable}}\ \text{on identical incidents, truth, slices and scoring}$$

Accuracy is a property of a system-plus-task-plus-denominator, not of a system. Until incidents, truth, slices and scoring are identical, ranking vendors by claimed accuracy is ranking their marketing departments.

## Alternates

- Buy the highest claim: fastest procurement, indefensible when live redo rate disappoints.
- Build everything in-house: full moat ownership, two quarters to trust flip, you operate the agent.
- Hybrid: vendor harness, owned data/memory/eval — usually the right seam, with portability contracted.

## Traps

- Treating vendor, in-house and benchmark accuracies as one scale and accusing someone of lying.
- Ignoring abstention and coverage: accuracy bought by refusing hard alerts.
- Scoring diagnosis while buying remediation; the fix rate is the autonomy-relevant number.
- Letting memory and eval data lock into the vendor, surrendering moat and negotiating power.
- Piloting without pre-registered thresholds, so any result can be declared success.

## Follow-ups

**1. Who is lying?**
Probably nobody; denominators differ. My job is to make the numbers comparable on our incidents before ranking anyone.

**2. What do you ask Vendor A first?**
Alert population, ground truth, abstention and coverage, diagnosis vs fix, lab vs live, cost per correct diagnosis — then replay access.

**3. Why is the benchmark so low?**
Vague prompts, noisy live-like telemetry, expert truth, no environment memory. It measures generic models on hard task definitions — a floor and a warning, not your expected live number.

**4. Build or buy?**
Decide on replay: buy harness/workflow if it wins on our denominator; own catalogue, change data, memory and eval either way.

**5. How do you price it?**
Cost per correct-and-used investigation by severity, with accuracy denominators and portability written into the contract.

**6. What would make you walk away?**
Refusal to replay on our incidents, memory/eval lock-in, or pilot trust metrics — redo and false-hypothesis rates — missing pre-registered thresholds.

## Closing

I would reconcile the claims by denominator, refuse to rank incomparable numbers, and move the decision onto our own replay set with trust metrics and portability terms — buying whichever system proves correct-and-used on our incidents, and owning the assets that compound either way.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source (primary): Meesho engineering blog, Khoj.AI 80% with stated method — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Source: Khushal Kumar, seed explainer post — https://lnkd.in/p/dtut_Run
- Source: Bharath B. (Relvy), OpenRCA harness effect and cost per investigation (author-reported) — https://www.linkedin.com/posts/bharathpbhat_root-cause-analysis-is-a-hard-problem-for-activity-7437569396291629056-faug
