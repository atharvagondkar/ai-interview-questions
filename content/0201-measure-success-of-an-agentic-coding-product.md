---
title: Measure success of an agentic coding product
group: AI Product Manager
order: 201
---
# Measure success of an agentic coding product

> Category: Metrics / agentic products · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You are the PM for an agentic coding product: a developer describes a task, the agent explores the codebase, edits files, runs tests and opens a pull request. How do you measure whether this product is succeeding — and how do you avoid fooling yourself with activity metrics?

## Angle

The interviewer is probing whether you measure verified completed work or theatrical activity: tokens burned, lines generated, tasks started. Strong answers define a unit of value a sceptical engineering leader would accept, then build guardrails for quality, trust, latency and cost per successful outcome.

## Model solution — key points

- **Define the unit of value first: a verified completed job.** For coding, that is a change that passes the repo's own tests and checks, survives human review with at most minor edits, and is merged — or, for non-merge tasks, accepted by the requester as done. Everything else (prompts sent, files touched, lines written) is input or activity, not success.
- **North star: verified jobs completed per active developer per week**, segmented by task type (bug fix, feature, refactor, test writing, migration) and difficulty. Segmentation matters because agents feast on easy, well-specified tasks; an unsegmented average hides whether the product helps on the work developers actually dread.
- **Measure the funnel with failure reasons, not just conversion.** Task started → agent produced a diff → tests pass → PR opened → review approved → merged → not reverted within, say, 14 days. Each drop-off gets a reason taxonomy: misunderstood spec, wrong files, failing tests, reviewer rejection, timeout, user abandonment. The taxonomy is the roadmap.
- **Quality guardrails that can veto growth.** Revert rate, post-merge defect rate on agent-authored changes versus human baseline, reviewer edit distance (how much of the diff humans rewrite), and security findings introduced. If verified jobs rise while reverts double, the product is borrowing success from the future.
- **Trust and control metrics.** Percentage of agent actions taken without approval versus approved, override/cancel rate mid-run, and how often developers narrow the agent's permissions after an incident. Adoption that depends on developers not noticing what the agent did is not adoption.
- **Efficiency: cost and latency per verified job, not per token.** A cheaper model that needs three retries and a human rescue is more expensive per success. Report p50/p95 wall-clock time to verified job, human minutes spent supervising or fixing, and inference cost per merged change; compare against the counterfactual of a developer doing it unaided.
- **Retention and expansion, honestly cohorted.** Weekly active developers who complete at least one verified job, cohorted by team and repo type; expansion from trial repos to production repos is a stronger signal than seats sold. Watch for novelty cohorts that spike then vanish once the easy tasks are done.
- **Eval layer underneath the product metrics.** A golden set of real repo tasks with checkable outcomes (tests pass, behaviour preserved), run on every model/prompt/harness change, reporting pass rate and pass^k-style reliability — succeeding once in five tries is a demo, succeeding five times in five is a product. Product metrics tell you what happened; evals tell you whether the next change will help.
- **Counterfactual discipline.** Where possible, compare teams with and without the agent, or stagger rollout, to estimate cycle-time and throughput effects. Self-reported "hours saved" surveys are supporting evidence, never the headline.

## Worked example

Hypothetical worked example (illustrative numbers only): in a pilot, 200 developers start 1,000 agent tasks in a week. The agent opens PRs for 620, tests pass on 540, reviewers approve 430 with minor edits, 390 merge, and 18 are reverted within 14 days. Headline activity says "1,000 tasks, 620 PRs". The honest number is 372 verified jobs (390 merged minus 18 reverted), a 37% verified completion rate, at a hypothetical cost of ₹1,900 of inference plus 22 human minutes per verified job. Segmenting shows bug fixes verify at 58% but multi-file features at 19% — so the roadmap conversation becomes spec clarification and test-generation for features, not celebrating PR volume. If a model upgrade lifts PRs to 700 but verified jobs stay at 372, it is not an improvement, whatever the demo looks like.

## Alternates — when each wins

- **Developer-time-saved as north star** — Wins when selling to engineering leadership on capacity: estimate from cycle-time deltas on comparable tasks, validated against merged outcomes, not surveys alone.
- **Acceptance rate of suggestions** — Wins for inline autocomplete products where the unit is a completion, not a job; it loses badly for autonomous agents because accepting a diff is not the same as it surviving review and production.
- **Revenue/seat expansion as primary** — Wins late, once verified-job quality is proven; used early it rewards selling seats into teams where the agent quietly fails.

## Common traps

- Reporting lines of code generated, tokens consumed or tasks started as success.
- Counting merged PRs without revert and defect guardrails.
- Averaging across task types so easy wins hide failure on valuable work.
- Ignoring human supervision time, making the agent look free.
- Survey-based hours-saved claims with no behavioural or outcome cross-check.

## Follow-ups

- **Developers love it but merged outcomes are flat. Ship more or fix first?** — Pointer: investigate the funnel drop-off and reviewer edit distance; delight without verified work is a demo, prioritise the blocking failure class.
- **How do you measure success for tasks with no tests to verify against?** — Pointer: acceptance criteria agreed upfront, human rubric review on a sample, and downstream signals like rework requests; label confidence lower.
- **A model upgrade doubles cost but lifts verified completion 5 points. Worth it?** — Pointer: compare cost per verified job and human minutes saved, per segment; route easy tasks to the cheap model.
- **How do you stop the team gaming the north star?** — Pointer: pair it with revert/defect guardrails and audit task difficulty mix; gaming shows up as easy-task inflation.
- **What is your weekly dashboard, in one screen?** — Pointer: verified jobs per active developer, funnel with top failure reasons, revert rate, cost and latency per verified job, eval pass rate.
- **Enterprise customer asks for proof of ROI before renewal. What do you show?** — Pointer: their own funnel, cohort cycle-time comparison, revert/defect parity with human baseline, and cost per verified job versus loaded developer cost.

## Closing (60–90 seconds)

"I would measure verified completed jobs, not activity. The north star is verified jobs per active developer per week — changes that pass the repo's tests, survive review and stay merged — segmented by task type so easy wins cannot hide failure on hard work. Around it: the full funnel with failure reasons, revert and defect guardrails that can veto growth, trust signals like override rate, and cost plus human minutes per verified job. Underneath, a golden set of real repo tasks gates every model or harness change. If PR volume rises but verified jobs, reverts or supervision time move the wrong way, I would say so plainly: that is theatre, not progress."

## Source

Paraphrased from: Amit Mutreja — LinkedIn — [source post](https://www.linkedin.com/posts/activity-7535662899428663296-0SGP) — practice-style AI PM interview scenario; the solution above is original.
