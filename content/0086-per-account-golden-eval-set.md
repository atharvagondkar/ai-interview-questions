---
title: Per-account golden eval set
group: Forward Deployed PM
order: 86
---
# Per-account golden eval set

> Category: Evals · Difficulty: medium · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design the eval set you will run for one account before every release that touches them.

## Solution

### Points

- Source: real operator questions + failure cases + adversarial/permission-negative cases; 200–500 items, stratified.
- Labels: expected answer/citation or rubric; customer SME reviews a sample; inter-rater agreement checked.
- Gate: no release ships to account if slice scores drop beyond agreed tolerance; report shared proactively.
- Refresh quarterly from production failures; retire stale items as docs change.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is their questions, their documents, their bar.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Real operator questions + past failures
+ adversarial / permission-negative cases
                        |
                        v
Golden set: 200-500 items, stratified by slice
labels = expected answer/citation or rubric
customer SME reviews sample; inter-rater agreement
                        |
                        v
Run before every release touching this account
                        |
                 Slice drop > tolerance?
                   yes /          \ no
                      v            v
                 Block release   Ship + share report
Refresh quarterly from production failures
```

## Deep dive — derivations, edge cases and decision rules

A golden set is a measurement instrument, so size it from the regression you must detect. For a pass-rate near $p$, the standard error of an observed rate on $n$ independent items is $\sqrt{p(1-p)/n}$. If the account's bar is $p=0.90$ and you must notice a drop to $0.85$ before release, the noise must be well under five points. With $n=200$, standard error is $\sqrt{0.9 \times 0.1/200} \approx 2.1$ points, so a five-point drop is only about $2.4$ standard errors — borderline. With $n=500$ it is $\approx 1.3$ points and the same drop is clearly visible. Stratification complicates this: a 500-item set split into ten slices leaves 50 per slice, where standard error near $p=0.90$ is $4.2$ points, so slice gates need wider tolerances or larger slice allocations for high-risk categories such as permission-negative cases, where a single failure may matter more than the rate. Use paired comparison — same items, old versus new version — because item difficulty cancels and far fewer items detect a real change.

$$\mathrm{SE} = \sqrt{\frac{p(1-p)}{n}}, \qquad n \approx \frac{z^{2} p (1-p)}{\delta^{2}}$$

For $\delta=0.03$ at $p=0.90$ with $z \approx 2$, $n \approx 4 \times 0.09/0.0009 = 400$ items for the headline rate alone.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose labelling costs ₹900 per item including SME review, and each release evaluation run costs ₹18,000 in inference and grading. A 400-item set costs ₹3.6 lakh to build. If it catches one bad release per year that would have caused ₹25 lakh in rework and credits, it pays back roughly sevenfold. Break-even: the set must prevent $3.6/25 \approx 14\%$ of one such incident annually, or equivalently the annual probability of a caught regression must exceed about $14\%$ if labelling is refreshed yearly. Sensitivity: doubling to 800 items halves variance but only cuts standard error by $1/\sqrt{2} \approx 29\%$, while labelling cost doubles to ₹7.2 lakh — so beyond roughly 400 items, spend on slice coverage and label quality before raw count, unless a regulated slice demands tighter bounds.

Edge cases: labels drift as policies and documents change, so version items with source-document dates and retire stale ones visibly; inter-rater disagreement often signals an ambiguous rubric rather than careless labellers, so adjudicate and rewrite criteria where agreement is low; an LLM judge can share the generator's blind spots, so calibrate it against human labels and never let it grade permission-negative cases alone; production failures added to the set create a biased, harder distribution, so keep a frozen representative core separate from a growing regression pack; near-duplicate items inflate $n$ without adding information, so deduplicate by intent and document source.

Protect the set from contamination and quiet overfitting: keep a held-out slice that prompt engineers never inspect item-by-item, rotate it when it leaks into tuning discussions, and log every change to items or labels with a reason. Calibrate any model judge monthly against fifty human-graded items, reporting agreement by slice; a judge that agrees overall but fails on refusal cases is worse than no judge, because it manufactures confidence precisely where risk concentrates. Share the release report with the account proactively, including failures, since a customer who sees your misses trusts your passes.

Decision rules: if a slice has under 30 items, then report counts, not percentages, and do not gate releases on it; if headline pass rate drops more than two standard errors on paired items, then block the release pending failure review; if any permission-negative item fails, then block regardless of aggregate score; if inter-rater agreement falls below $80\%$ on a sampled audit, then fix the rubric before trusting trend lines; if over $15\%$ of items reference superseded documents, then refresh the set before the next release gate.

### Sources

- [Anthropic: Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [OpenAI Cookbook: Getting Started with OpenAI Evals](https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

their questions, their documents, their bar

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Source: real operator questions + failure cases + adversarial/permission-negative cases; 200–500 items, stratified. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to their questions, their documents, their bar; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Labels: expected answer/citation or rubric; customer SME reviews a sample; inter-rater agreement checked. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Gate: no release ships to account if slice scores drop beyond agreed tolerance; report shared proactively. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove their questions, their documents, their bar and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Per-account golden eval set”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is their questions, their documents, their bar. I would start by source: real operator questions + failure cases + adversarial/permission-negative cases; 200–500 items, stratified. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
