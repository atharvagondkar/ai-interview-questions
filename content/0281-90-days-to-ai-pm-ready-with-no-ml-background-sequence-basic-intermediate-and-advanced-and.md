---
title: '90 days to AI-PM-ready with no ML background: sequence Basic, Intermediate and Advanced — and defend your skips'
group: AI Product Manager
order: 281
---
# 90 days to AI-PM-ready with no ML background: sequence Basic, Intermediate and Advanced — and defend your skips

> Category: Career transition / learning sequencing · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Vendor statistics in sources are vendor-reported and non-general; author claims are labelled.

## Prompt

You are a PM with no ML background and 90 days to become credible for AI PM roles. Sequence your learning across Basic (ML/data/SQL/AI UX/PRD/metrics/eval), Intermediate (prompting/RAG/fine-tuning/cost/guardrails/drift) and Advanced (agents/infra/build-vs-buy/governance/ROI/leading). Defend the order, what you deliberately skip or defer, where SQL and evals sit and why, and what proof artefact closes each phase. Timelines in source posts are author claims — treat 90 days as a constraint to plan against, not a promise.

## Angle

sequence by prerequisites and proof gates, not by topic fashion — evals and metrics before agents, skips defended explicitly

## Model solution — key points

- Start with role type and diagnostic, not a course list: review 5-10 target job descriptions, decide AI-enabled vs Applied vs Core AI PM, and run evidence tests (write SQL, define an eval bar, price a token bill) to find the binding constraint. Ninety days spent on the wrong role type or already-known material is the commonest failure; the plan must name the target role family first.
- Basic phase first because it is prerequisite, not because it is easy: how ML/LLMs work at PM depth, data literacy + SQL, when ML is not the right solution, AI UX, AI PRDs, success metrics and basic model evaluation. SQL timing is a defended decision: early if target JDs and your gaps demand data fluency (seed: do not skip SQL), later if analytics support exists — either way state the trade-off instead of copying a roadmap.
- Evals before advanced building: define success metrics and a small golden set before RAG tuning or agents, otherwise every later artefact is an unmeasured demo. This ordering (metrics/eval in Basic, prompting/RAG after) is what separates a transition plan from a tools tour; prompting skill without an eval bar cannot be distinguished from luck in an interview.
- Intermediate phase as escalation ladder: prompting, then retrieval/RAG, then fine-tuning only with evidence, because each step changes budget, timeline and failure modes. Add cost modelling, guardrails and drift monitoring in the same phase — a shipped build without a cost-at-scale check and failure log proves enthusiasm, not product judgment.
- Advanced topics as awareness-plus-judgment in 90 days, not mastery: agent workflows, infrastructure trade-offs, build vs buy, governance, ROI and leading AI teams. Sequence them last because they presuppose eval/cost/guardrail fluency; claiming Advanced depth without Intermediate proof is exactly what interviewers probe and puncture.
- Explicit skips with reasons: training foundation models, advanced ML maths, architectures from scratch, every agent framework, certificate collecting. Depth calibration — must-understand vs work-with vs safely-ignore — is a feature of the plan, and naming skips shows prioritisation under constraint, a core PM skill being tested.
- Proof gates close phases: Basic = metrics/eval teardown with a defined bar; Intermediate = shipped prompting/RAG build with eval criteria written before the prototype, failure log, one before/after number; Advanced = agent/governance/ROI case with shutdown criteria. Day-30/60/90 artefacts, not hours studied, are the milestones.
- Interview prep last, as positioning: once a shipped project with real eval numbers exists, prepare the 3/5/10-minute project story and application funnel (fit/stretch/dream buckets). Prep before proof produces fluent answers with nothing underneath; the sequence foundation -> application -> positioning is the answer's spine.

## Diagram

```text
Diagnostic: target role + evidence tests (SQL, eval bar, token bill)
        |
        v
Basic (days 1-30): ML/LLM fluency, data + SQL, AI UX, PRD, metrics, evals
        |  proof gate: teardown + defined eval bar
        v
Intermediate (days 31-60): prompting -> RAG -> fine-tune only with evidence
        |  + cost, guardrails, drift | proof: shipped build, before/after numbers
        v
Advanced (days 61-90): agents, infra, build-vs-buy, governance, ROI
        |  proof gate: agent/governance case with shutdown criteria
        v
Positioning: 3/5/10-minute project story -> applications -> mocks
```

## Worked example

Hypothetical plan, labelled as such: days 1-30 Basic — ML/LLM fluency, SQL patterns, metrics and a 50-query eval set for a chosen use case; artefact: teardown + eval bar. Days 31-60 Intermediate — prompting then RAG prototype shipped to 5 internal users, eval criteria pre-written, failure log, cost modelled at 10,000 users; artefact: before/after quality and cost numbers. Days 61-90 Advanced-lite + positioning — agent workflow design, build-vs-buy and governance case, portfolio write-up, 3/5/10-minute story, applications in fit/stretch/dream buckets, mock interviews using the shipped numbers. Skipped deliberately: fine-tuning hands-on, model training, framework tourism. If SQL evidence test at day 0 already passes, those hours move to evals — the diagnostic, not the calendar, drives allocation.

## Alternates

- **Foundations-first three-tier sequence.** Wins when gaps are Basic (metrics/evals/SQL) and target roles are Applied AI PM: prerequisites compound and proof is measurable. Loses if motivation needs a build early or the candidate already ships AI features.
- **Build-first inversion.** Wins for already-technical PMs who learn by shipping: small agents first, failure log drives study. Loses when builds stay unmeasured demos with no eval/cost discipline.

## Traps

- Listing topics in roadmap order with no prerequisites, exit criteria or skips — a syllabus recital, not a sequence.
- Agents and fine-tuning before metrics/evals, producing demos that cannot be measured or defended.
- Treating author timelines (90 days, 12 months) as guarantees instead of author claims to plan against.
- Reconstructing the seed's 18 individual steps, which are in a carousel image, not public text.
- Interview prep as a parallel syllabus from day 1, before any shipped proof exists to talk about.

## Follow-ups

**1. Why evals before agents?**
Agents multiply cost, failure surface and autonomy; without a golden set and bar you cannot tell improvement from variance, and interviewers know it.

**2. When does SQL actually matter?**
Depends on role type and team analytics support; defend timing from JD evidence and your diagnostic, noting sources disagree (first vs intermediate vs late).

**3. What do you show at day 30/60/90?**
Artefacts: eval teardown, shipped build with failure log and cost model, governance/ROI case plus project story — not course completions.

**4. Build-first or foundations-first?**
Both appear in sources; building early motivates and surfaces gaps, foundations prevent unmeasured demos. Hybrid: tiny build inside Basic, measured build in Intermediate.

**5. What if the target is Core AI PM, not Applied?**
Re-weight toward model/infra depth and technical rounds; 90 days becomes a longer plan — say so rather than pretending the same sequence fits.

**6. How do you know you are ready to apply?**
Tier gates passed with artefacts, mock-loop rubric scores stable, project story survives follow-ups on eval/cost/failures.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Sequencing/diagnostic logic with prerequisites and gates | 30 |
| Entry points, skips and depth calibration defended | 25 |
| Proof artefacts, metrics/evals/cost evidence | 20 |
| Trade-offs, traps and stakeholder handling | 15 |
| Honesty on author claims and timelines | 10 |

## Closing

My sequence starts with diagnosis, not courses: pick the AI PM type from real job descriptions, run evidence tests, and find the binding constraint. Then Basic first — ML fluency, data and SQL, when not to use ML, AI UX, PRDs, metrics and basic evaluation — because those are prerequisites for judging everything later. Intermediate is an escalation ladder, prompting to RAG to fine-tuning only with evidence, with cost, guardrails and drift in the same phase. Advanced topics come last as judgment, not claimed mastery. I would defend explicit skips — model training, advanced maths, framework tourism — and close each phase with an artefact: an eval teardown, a shipped build with a failure log and cost model, then a governance and ROI case. Interview preparation goes last, as positioning on top of proof. That ordering is the product judgment the transition is meant to demonstrate.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Nikita Chepuri, LinkedIn post 2026-12-22 (seed: 18 steps, 3 tiers; individual steps in carousel image, not reconstructed), with Anand Sagar 90-day plan, HelloPM role-type-first and Huryn wrong-order posts. No company attribution; author claims/timelines unverified.
- Source: https://lnkd.in/p/d-tKCHGw
