---
title: Design tiered CI/CD eval gates that actually block bad merges
group: AI Engineering
order: 208
---
# Design tiered CI/CD eval gates that actually block bad merges

> Category: Eval infrastructure / CI-CD · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your team has eval dashboards, yet regressions still merge because nobody is forced to look. Design tiered CI/CD eval gates for an LLM/agent system that genuinely block bad merges without making every pull request wait hours.

## Angle

Dashboards inform; gates decide. The tested skill is engineering a gate that is fast enough to run, statistically sound enough to trust, and socially strong enough that bypassing it is harder than fixing the regression.

## Model solution — key points

- **Tier by cost and signal, like a test pyramid.** Tier 0, every commit, seconds: schema/format validation, deterministic checks, prompt and tool-schema linting, unit tests with mocked model/tool responses. Tier 1, every PR, minutes: a fast golden slice with deterministic and cheap-judge grading, retrieval checks, trajectory assertions on mocked tools. Tier 2, pre-merge or nightly, tens of minutes: full golden set, repeated agent trials, security/red-team scans. Tier 3, release: human approval with the full report attached to the change.
- **A gate is baseline + threshold + non-zero exit.** Compare against the current main-branch baseline on identical cases (paired), fail the build when a per-slice bar is breached or a regression exceeds a pre-set tolerance, and make the CI status check required for merge. If the pipeline can go red and still merge, you have a dashboard with extra steps.
- **Use paired statistics, not raw score deltas.** On identical cases, what matters is discordant pairs — cases that flipped pass→fail versus fail→pass — assessed with a paired test such as McNemar's, plus effect size. This separates real regressions from judge noise far better than comparing two averages, especially on sampled subsets.
- **Separate flaky from regressed.** Non-determinism means some cases flip run to run. Track per-case flip history, re-run borderline failures a bounded number of times, and quarantine chronically flaky cases into a tracked list with owners and expiry — never silently delete them, and never let flakiness become a blanket excuse to ignore red builds.
- **Version and digest the suite.** Content-addressed digest of cases, rubric, judge model/version and harness code recorded on every run. A score change caused by editing the eval set must be visible as such, reviewed like code, and never smuggled in with the feature change it conveniently passes.
- **Meta-test the gate itself.** Mutation checks: corrupt known-good answers or break a tool mock and confirm the gate goes red. A gate that has never been seen to fail is assumed broken. Periodically replay historical regressions and verify the current suite would have caught them.
- **Make runs hermetic and replayable.** Recorded tool fixtures, pinned model/judge versions, seeded sampling, cached judge verdicts keyed by input/output/rubric hash. Any red build must be reproducible locally from the PR report, or engineers will learn to re-run until green.
- **Report for the author, not for leadership.** The PR comment shows: verdict, per-slice deltas versus baseline, the specific cases that flipped with diffs, flaky-case notes, and cost/latency deltas. A gate whose failures are undebuggable gets bypassed; a gate that shows the exact broken case gets fixed.
- **Govern bypasses explicitly.** Emergency override requires a named approver, a written reason, and an automatic follow-up ticket; override rate is a tracked metric. If overrides exceed a small threshold, the gate — its speed, flakiness or bars — is the thing to fix, in the open.
- **Include non-quality gates.** Latency and cost-per-success budgets, security scans for injection and PII leakage, and variance limits for agents (run-to-run spread is itself a quality signal). A change that is 1 point better and 3× the cost should fail a budget gate, not sail through.

## Worked example

Hypothetical worked example (illustrative numbers only): a PR changes the retrieval chunking. Tier 0 passes in 40 seconds. Tier 1 runs 250 golden cases in 6 minutes: overall pass rate 86.4% versus baseline 87.1%, inside tolerance — but the policy slice falls 92% → 81%, with 14 pass→fail flips against 3 fail→pass, a paired difference well beyond noise. The required status check blocks merge; the PR report lists the 14 flipped cases, all citing a newly split policy document whose exception clause now lands in a separate chunk. The author adds parent-chunk context for policy documents, Tier 1 goes green, Tier 2 nightly confirms on the full 900-case set. Without per-slice paired gating, the average would have waved this through.

## Alternates — when each wins

- **Nightly-only full evals with next-day revert** — Wins when eval cost is extreme and release cadence is slow; loses the moment deploys are continuous, because regressions reach users first.
- **Shadow/canary gating instead of CI gating** — Wins for distribution-dependent quality that offline cases cannot represent; combine with CI gates rather than replacing them.
- **Human-approval-only release gate** — Wins for tiny teams with rare releases; it does not scale and degrades into rubber-stamping without automated evidence attached.

## Common traps

- Dashboards and reports that no merge is actually blocked by.
- Single average threshold, so slice regressions pass inside noise.
- Unpaired comparisons and tiny samples argued over as if precise.
- Flaky cases deleted or ignored until red builds mean nothing.
- Eval set edited in the same PR as the feature, unreviewed.
- Gates so slow that bypassing them becomes team culture.

## Follow-ups

- **The full suite takes 90 minutes. How do you tier it?** — Pointer: fast representative slice per PR, full suite pre-release/nightly, caching and parallelism; measure gate latency like a product metric.
- **Judge scores are noisy run to run. How does the gate cope?** — Pointer: temperature 0, pinned judge, paired flips, bounded re-runs, tolerance bands sized from measured variance.
- **How do you stop threshold-gaming — lowering bars to merge?** — Pointer: bar changes are separate reviewed changes with justification; track bar history and override rate.
- **Agent evals need repeated trials. Where do they fit?** — Pointer: few trials on a core slice in Tier 1, full pass^k measurement in Tier 2; variance itself gated.
- **A regression slips through anyway. What changes?** — Pointer: the production failure becomes a golden case, replay verifies the gate now catches it, blameless review of which tier should have fired.
- **Who owns the gate?** — Pointer: a named owner outside the feature team with authority over bars and bypass policy, or deadlines will own it instead.

## Closing (60–90 seconds)

"A gate that cannot block a merge is a dashboard. I would tier evals by cost — deterministic checks every commit, a fast golden slice per PR, the full suite with repeated agent trials pre-release, human approval with evidence attached — and make the status check required. Comparisons are paired against baseline on identical cases, with per-slice bars so averages cannot hide policy regressions, flaky cases quarantined with owners rather than deleted, and the suite versioned by digest so editing the test is a reviewed change. Mutation-test the gate so you know it can fail, report flipped cases in the PR so failures are fixable, and govern overrides explicitly. Speed, statistics and social enforceability together are what make gates real."

## Source

Paraphrased from: Kehinde Ogunlowo — LinkedIn — [source post](https://www.linkedin.com/posts/kehinde-ogunlowo_llmops-aievaluation-llmevals-activity-7514634100801015808-TP1-) and Shreyansh Sharma — LinkedIn — [source post](https://www.linkedin.com/posts/sharma-shreyansh_aitesting-agenticai-llmevaluation-activity-7455116523515564032-003D) — practice-style study posts on CI eval gates; the solution above is original.
