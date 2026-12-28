---
title: Optimise the brute force live and explain every change
group: Forward Deployed Engineering
order: 164
---
# Optimise the brute force live and explain every change

> Category: Coding / optimisation · Difficulty: medium · Company: Google · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

You're given a working brute-force solution and asked to optimise it step by step, explaining each change as you go. How do you profile where the time actually goes, choose the next optimisation, and prove each step didn't break correctness?

## Angle

Narrated optimisation: measure, hypothesise, change one thing, re-verify — communication is scored.

## Model solution — key points

- Establish the baseline first: correct brute force, complexity stated, tests/edge cases captured, and a timing harness with representative input sizes — you cannot claim an optimisation you didn't measure.
- Profile before optimising: find the hot loop / dominant term empirically (timing by section, input-size scaling) instead of guessing; most brute forces die in one repeated sub-computation.
- Apply the standard ladder in order, one rung at a time: eliminate redundant recomputation (memoise/cache), better data structure (hash set/map, heap), prune the search space, then algorithmic change (two pointers, sliding window, DP, divide and conquer) — explaining the invariant each rung preserves.
- State the trade-off of every change: time vs memory, average vs worst case, code complexity vs gain. An optimisation that doubles memory for 10% speed at a customer with constrained infra may be the wrong call — say so.
- Re-run correctness after each step, including the edge cases the brute force handled by accident (empty input, duplicates, overflow, ties). Keep the brute force as an oracle and diff outputs on random small inputs.
- Know when to stop: when the bottleneck moves elsewhere (I/O, network, the customer's API rate limit) or the remaining gain isn't worth the complexity — and say what you'd do with another hour.

## Worked example

Pair-finding brute force O(n^2) on n=50,000: ~2.5B comparisons, 41s. Profiling shows the inner scan dominates. Hash-set lookup makes it O(n): 0.03s, memory +38MB — stated explicitly. Oracle diffing on 10,000 random small cases vs the brute force: zero mismatches, including duplicate-heavy inputs where the first optimised draft had a bug the tests caught.

## Alternates — when each wins

- **Approximate/heuristic solution** — When exact optimisation hits a wall (NP-hard flavour): bounded-error heuristic with the error stated and measured.
- **Precompute offline** — When queries repeat: shift cost to build/index time, pay memory/storage instead of latency.

## Common traps

- Optimising by intuition without a baseline or profile — narrating guesses as engineering.
- Changing three things at once, so neither you nor the interviewer knows what helped or broke.
- Claiming big-O wins while ignoring constant factors, memory, or the actual input size at the customer.
- Deleting the brute force instead of keeping it as a correctness oracle.

## Follow-ups

- **Your optimisation is faster on your test but slower on the customer's data shape. Why?** — Distribution matters: sorted/duplicate-heavy/skewed inputs change constants and worst cases; benchmark on representative shapes, add adaptive fallback.
- **Memory is capped hard. Which rung do you skip?** — Memoisation/hash-heavy approaches; prefer streaming/two-pointer/in-place, state the time cost of the cap.
- **How do you optimise when the bottleneck is an external API, not CPU?** — Batching, caching, parallelism within rate limits, fewer round trips — profile end-to-end, not just the function.
- **Interviewer doubles input size mid-round. What breaks first?** — Quadratic terms and memory; show scaling table, name the next algorithmic change before it hurts.
- **When is brute force actually the right production answer?** — Small n, rare execution, correctness-critical — simplicity wins; quantify the threshold instead of hand-waving.
- **How do you explain a DP optimisation to a non-technical customer stakeholder?** — Analogy plus outcome numbers: 'we stop re-answering the same sub-question; report goes from 40 minutes to under a minute.'

## Closing (60–90 seconds)

Measure, find the hot spot, change one thing, prove correctness against the brute force, state the trade-off. Optimisation is a narrated experiment, not a bag of tricks — especially in front of a customer.

## Source

Paraphrased from: Aced (formerly Exponent) LinkedIn post, 2026-12-11: claimed Google FDE question — optimise brute-force and explain changes (Aced's claim, unverified) — [source post](https://www.linkedin.com/posts/aced-io_interviewprep-google-forwarddeployedengineer-activity-7537261240734105600-a9pn)
