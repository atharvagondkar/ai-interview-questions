---
title: 'How do you evaluate an incident agent when production data expires, alerts are vague, and engineers almost never rate investigations?'
group: AI Engineering
order: 259
---
# How do you evaluate an incident agent when production data expires, alerts are vague, and engineers almost never rate investigations?

> Category: Incident-agent evaluation · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You own evaluation for an incident-investigation agent. Telemetry retention is 30 days, many alerts say little more than 'users report issues', engineers rate about 2% of investigations, and leadership wants one accuracy number to gate releases. Design the evaluation system: ground truth, replay mechanics, leakage controls, scoring splits and release gates. What number do you give leadership, and what do you refuse to collapse into it?

## Angle

The strong answer refuses the single number and builds triangulation: downvote/outcome/postmortem truth, shadow replay with the clock pinned, inconclusive accounting for expired data, decoys and leakage control, diagnosis vs remediation vs abstention scored separately, coverage beside accuracy. Public anchors: Khoj.AI's downvote truth set and shadow replay, Cleric's outcome monitor and its silence-is-not-a-fix failure, ORCA-bench's vague-prompt degradation, Rootline's leakage removal.

## Model solution — key points

- Ground truth from multiple weak labellers: sparse votes, postmortem-confirmed causes for severe incidents, outcome monitoring (proposed fix equals applied fix, issue resolved and stayed resolved), sampled expert review. Document each labeller's bias; the 2% who vote are not a random sample.
- Shadow replay with pinned clock: candidate sees only telemetry, changes and memory available at incident time. Expired/retention-limited data scores inconclusive and counts against coverage, never silently dropped or scored wrong.
- Leakage and decoy discipline: strip fault-injection artefacts from logs, restrict evidence to the incident window, include decoy deployments and unrelated changes so change-first cannot cheat, hand-audit a sample of replays for lookahead.
- Score splits that predict trust: diagnosis accuracy, diagnosis-plus-acceptable-fix rate, abstention quality on unknowable/vague alerts, false-hypothesis rate, cost per correct diagnosis. Vague alerts are a designed test slice, since benchmark evidence shows accuracy collapses there.
- Judge design: LLM judge sees tool signatures and hypothesis trail, calibrated against human-labelled samples, with judge disagreement sampled for review. Judge scores never replace outcome truth where outcome truth exists.
- Release gate as a vector: accuracy on gradeable incidents, coverage, diagnosis/fix split, vague-slice performance and cost must all clear pre-registered thresholds; a candidate improving accuracy by shrinking coverage fails the gate.

## Diagram

```text
Truth: votes + outcomes + postmortems + review
        |
        v
Replay set frozen at incident time
        |
        v
Candidate investigates in shadow
        |
        v
Diagnosis / fix / abstention graded separately
        |
        v
Coverage + inconclusive reported
        |
        v
Vector release gate, pre-registered
```

## Worked example

Hypothetical worked example (illustrative numbers only). Leadership asks whether candidate v9 beats v8's '84%'. Decomposition shows v8: 200 replayed, 150 gradeable, 126 correct — 84% of gradeable, 75% coverage, diagnosis-plus-fix 61%, vague-alert slice 44%. Candidate v9: 200 replayed, 168 gradeable because retention-aware queries recover more windows, 138 correct — 82% of gradeable but 84% coverage, diagnosis-plus-fix 68%, vague slice 57%, cost per correct diagnosis down 18%. The single-number answer says v9 regressed; the vector answer says v9 is better on every dimension that predicts on-call trust and ships it. The same review quarantines a memory entry credited from silence — error stopped, no observed fix — which three replay verdicts had cited. Evaluation quality, not model quality, was the release blocker, and fixing the bookkeeping changed the decision.

The quantitative spine to state out loud is:

$$\text{report}=\left(\frac{\text{correct}}{\text{gradeable}},\ \frac{\text{gradeable}}{\text{all}},\ \text{diagnosis+fix},\ \text{vague slice},\ \text{cost per correct}\right)$$

Accuracy without coverage rewards shrinking the denominator; diagnosis without fix overstates readiness for autonomy; a blended score hides the vague-alert slice where real incidents live. The vector is the honest unit of release decision.

## Alternates

- Vote-only evaluation: simple, but 2% biased labelling cannot gate releases and teaches memory the voters' selection effects.
- Public benchmark only (ORCA-bench/OpenRCA): independent floor and vendor comparison, but not your alert mix, catalogue or change patterns.
- Lab fault injection only: perfect truth, leakage-prone, distribution differs from production; use as regression suite beside replay.

## Traps

- Scoring expired-data replays as wrong, or dropping them and inflating accuracy while coverage rots.
- Lookahead through memory, postmortems or post-incident telemetry visible in replay.
- Crediting fixes from silence without observing the change; recurrence then confirms a hallucination.
- One blended accuracy hiding diagnosis/fix split, abstention quality and the vague-alert slice.
- LLM judge grading with full tool results and outcome knowledge, leaking the answer into the grade.

## Follow-ups

**1. What single number do you give leadership?**
None alone: accuracy on gradeable incidents always paired with coverage, plus diagnosis-plus-fix and cost per correct. If forced to headline one, headline correct-and-used rate on live incidents.

**2. How do you label when nobody votes?**
Outcome monitoring with observed-change requirement, postmortem truth for severe incidents, sampled expert review — triangulated, biases documented.

**3. How do vague alerts change design?**
They are a first-class eval slice and a product case for abstention/clarification; benchmark evidence shows large accuracy drops, so vague-slice performance gates releases.

**4. How do you stop the agent cheating replay?**
Pinned clock, window-restricted evidence, decoy changes, stripped injection artefacts, hand-audited samples.

**5. When is abstention correct?**
When decisive evidence is missing or expired; graded as correct behaviour on unknowable incidents, penalised only when evidence was sufficient.

**6. How often do you refresh the replay set?**
Continuously as incidents accrue, with frozen versioned sets per release gate so candidates compare on identical denominators.

## Closing

I would give leadership a small vector with pre-registered thresholds instead of one gameable number, build truth by triangulation because no labeller suffices alone, and treat coverage, inconclusive accounting and leakage control as the difference between evaluation and theatre.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source (primary): Meesho engineering blog, Khoj.AI evaluation design — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Source: Khushal Kumar, seed explainer post — https://lnkd.in/p/dtut_Run
- Source: Abhilash Reddy Somigari, Rootline eval honesty (lab) — https://www.linkedin.com/posts/abhilashreddysomigari_aiengineering-agenticai-sre-share-7535515676816367616-fXRu
