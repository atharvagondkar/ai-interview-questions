---
title: 'Diagnose this candidate: strong RAG demos, weak metrics and evals, no cost model — where is the real gap?'
group: AI Product Manager
order: 282
---
# Diagnose this candidate: strong RAG demos, weak metrics and evals, no cost model — where is the real gap?

> Category: Skill-gap diagnostic / coaching · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Vendor statistics in sources are vendor-reported and non-general; author claims are labelled.

## Prompt

A PM candidate shows polished prompting and RAG demos, but cannot define success metrics, has no eval set, and has never modelled unit cost. Diagnose where the real gap is, what their entry point into the three tiers should be, what the next four weeks look like, and how you would verify the gap is closing. Distinguish skill gaps from positioning gaps, and say what you would not ask them to learn yet.

## Angle

the binding constraint is Basic-tier measurement, not more Intermediate building — demos without evals are unpriced, unmeasured risk

## Model solution — key points

- Name the pattern: Intermediate building skill on a missing Basic foundation. Prompting/RAG fluency is real and should be credited as the skill anchor, but metrics, evals and cost are prerequisites that were skipped — the candidate can make a system respond, not yet prove it should ship.
- Run evidence tests before prescribing: define the success metric and eval bar for their own demo, build a 30-50 query golden set with pass/fail criteria, price the demo at 10,000 users including retries and human review. Where they stall is the diagnosis; self-ratings and course lists are not evidence.
- Entry point is mid-Basic, not step one and not Advanced: skip re-learning prompting/RAG mechanics, double metrics/evals/cost. Restarting from zero wastes the anchor and demotivates; jumping to agents compounds unmeasured autonomy on an unmeasured base.
- Depth calibration: must-understand = metrics, evaluation, cost/latency/quality trade-offs, failure analysis; work-with = their existing RAG/prompting; safely-ignore for now = fine-tuning depth, agent frameworks, model internals. The four-week plan only funds the must-understand gap.
- Week structure: week 1 metrics + eval design on their existing demo; week 2 golden set, failure taxonomy, baseline scores; week 3 cost model and guardrail/drift checks, one improvement iteration measured against the bar; week 4 write-up with before/after numbers and a shutdown criterion. Each week ends in an artefact, not study hours.
- Verify closure with re-tests, not vibes: same evidence tests re-run, eval set catches a deliberately degraded prompt, cost model survives sensitivity checks, and a mock deep-dive on failures. Weak-area re-drill continues until scores are stable across two attempts.
- Positioning gap separately: demos currently signal AI-powered builder; target AI PM roles need product judgment evidence — problem choice, metric, trade-offs, kill criteria. Reframe the same project as a case with those elements rather than building a new demo.
- What not to learn yet: agents, fine-tuning, new frameworks, certificates. Each widens the demo surface while the measurement hole stays open; sequencing discipline is part of the diagnosis being tested.

## Diagram

```text
Anchor strength: prompting + RAG demos (Intermediate building)
        |
        v
Evidence tests: define metric? build golden set? price at 10,000 users?
        |
        v
Binding gap (Basic): success metrics + evals + unit-cost model
        |
        v
4-week backfill on same demo: metrics -> golden set -> cost/guardrails
        |
        v
Re-test: degraded prompt caught, cost sensitivity, failure deep-dive
        |
        v
Proof: baseline -> failure taxonomy -> measured improvement -> shutdown bar
```

## Worked example

Hypothetical numbers, labelled as such: candidate's RAG demo answers 20 hand-picked questions impressively. Evidence test: asked for a golden set, they produce 10 happy-path queries; cost model missing — at a hypothetical 0.02 currency units per query plus retries, 10,000 daily users is roughly 200+/day before human review, never computed. Four-week fix on the same demo: 50-query golden set reveals 68% pass, failures concentrated in stale documents and ambiguous queries; one retrieval fix lifts pass to 79% with cost per successful answer stated. The artefact changes from 'look at my demo' to 'baseline, failure taxonomy, measured improvement, unit cost, shutdown bar' — the exact evidence AI PM interviews probe.

## Alternates

- **Backfill Basic on the existing build.** Wins when the demo is salvageable and anchor skill is real: fastest credible proof, no new project needed. Loses if the use case itself was poorly chosen and cannot carry metrics.
- **New measured project from scratch.** Wins when the original demo's problem choice is indefensible; loses four weeks to rebuilding surface area the candidate already has.

## Traps

- Prescribing more building (agents, fine-tuning) for a measurement gap; the demo gets bigger, the hole stays.
- Restarting the candidate at step one and ignoring their real anchor skill.
- Accepting self-assessment or course completion as diagnosis instead of evidence tests.
- Confusing AI-powered PM positioning (uses AI well) with AI PM proof (ships measured AI product).
- No verification step: a plan with no re-test cannot show the gap closed.

## Follow-ups

**1. How do you tell a skill gap from a confidence gap?**
Evidence tests under mild pressure: if they can produce the eval set when prompted with structure, it is practice/positioning; if concepts are missing, it is skill.

**2. What if they resist going back to Basic topics?**
Show the interview probe: one follow-up on cost or eval bar collapses the demo story. Frame Basic as unlocking credit for work already done.

**3. Which single artefact proves the fix?**
Measured before/after on their own build: golden set, failure taxonomy, cost per successful outcome, shutdown criterion.

**4. When do agents enter their plan?**
After eval/cost/guardrail gates pass on the current build; autonomy is earned by measurement, not enthusiasm.

**5. How does this differ for a team, not a candidate?**
Same diagnostic at team level: capability tiers, binding constraint, sequenced hiring/learning; org version appears in the agents-before-evals question.

**6. What role does SQL play here?**
Only if metrics work requires self-serve data; diagnose from the artefact, not from a generic roadmap step.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Sequencing/diagnostic logic with prerequisites and gates | 30 |
| Entry points, skips and depth calibration defended | 25 |
| Proof artefacts, metrics/evals/cost evidence | 20 |
| Trade-offs, traps and stakeholder handling | 15 |
| Honesty on author claims and timelines | 10 |

## Closing

The diagnosis is a skipped foundation, not a lack of talent: Intermediate building skill sits on missing Basic measurement — no metrics, no eval set, no cost model — so the demos are unmeasured and unpriced. I would confirm that with evidence tests on their own project, credit prompting and RAG as the skill anchor, and set the entry point at mid-Basic rather than restarting or jumping to agents. The next four weeks backfill must-understand depth on the existing build: metrics and eval design, a golden set with a failure taxonomy, a cost model with guardrails, and a write-up with before-and-after numbers and a shutdown criterion. Closure is verified by re-running the same tests, not by hours studied. Agents and fine-tuning wait until measurement gates pass. That sequence turns a demo into product evidence, which is what AI PM hiring actually tests.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Nikita Chepuri seed entry-point diagnostic (2026-12-22), HelloPM skill-anchor post, The Product Sprints depth tiers (slug-derived name) and Anand Sagar eval-first plan. No company attribution; author claims unverified.
- Source: https://lnkd.in/p/d-tKCHGw
