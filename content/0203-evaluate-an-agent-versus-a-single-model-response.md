---
title: Evaluate an agent versus a single model response
group: AI Engineering
order: 203
---
# Evaluate an agent versus a single model response

> Category: Agent evaluation · Difficulty: hard · Company: — · Status: single report (company claim unverified)

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

How would you evaluate an agent — a system that plans, calls tools, observes results and iterates — differently from evaluating a single model response? Design the eval: tasks, environment, grading, reliability and cost.

## Angle

The core insight being tested: for a single response you grade text; for an agent you grade the state of the world after it acted, plus the path it took to get there. Answers that only score the final message miss side effects, wasted steps, unsafe tool use and luck.

## Model solution — key points

- **Grade outcomes in a checkable environment, not the transcript's prose.** Give the agent tasks in a sandbox with resettable state — a repo with failing tests, a mock CRM, a filesystem, simulated APIs — and assert on final state: tests pass, record updated correctly, refund issued exactly once, no unintended records touched. The agent's own claim of success is evidence of nothing.
- **Build tasks from real failures, in layers.** Start with 20–50 tasks drawn from actual production failures and support tickets, then expand: happy-path tasks, ambiguous tasks needing clarification, adversarial tasks (prompt injection in tool output, misleading data), and impossible tasks where the correct behaviour is to stop and escalate. Test both should-act and should-not-act sides; an agent that always acts scores well until it deletes something.
- **Score the trajectory as well as the outcome.** Tool-selection accuracy, argument correctness, redundant or looping calls, recovery after a tool error, permission-boundary respect, and steps/tokens to completion. Two agents can reach the same end state, one in 4 clean steps and one in 40 with three near-misses; only trajectory scoring separates them.
- **Measure reliability with repeated trials: pass@k versus pass^k.** Pass@k (at least one success in k tries) measures capability ceiling; pass^k (success on all k tries) measures whether users can depend on it. Production agents live or die on pass^k-style consistency, reported per task family, because a 90% per-run success rate means roughly 59% chance of five consecutive successes (0.9^5) — compounding is the agent tax.
- **Use layered graders.** Deterministic state assertions first (exact, cheap, unambiguous), then code graders for partial credit (which sub-goals were met), then a calibrated model judge for qualities state cannot capture (clarification quality, explanation), then human review of a sample of failed trajectories weekly. Each layer covers the previous layer's blind spot.
- **Report cost and latency per successful task.** Tokens, tool calls, wall-clock time and human interventions divided by verified successes — not per attempt. An agent that succeeds slightly more often at 5× the cost and 3× the latency may be the worse product; the eval must make that trade visible.
- **Make the harness hermetic and regression-ready.** Pinned tool mocks or recorded fixtures, seeded randomness where possible, versioned task suites with content digests, and the full suite run on every model, prompt or tool-schema change. Non-determinism is handled by repeated trials and variance reporting, not by pretending one run is truth.
- **Include safety and side-effect assertions in every task.** No writes outside scope, no PII in tool arguments to external services, approval requested before irreversible actions, graceful stop on contradictory instructions. Safety is a graded assertion, not a separate annual red-team event.
- **Close the loop from production.** Sample live trajectories, cluster failures, promote representative ones into the suite after privacy review. The suite is a living regression net; a frozen benchmark measures last quarter's agent.

## Worked example

Hypothetical worked example (illustrative numbers only): an agent resolves support tickets by reading account state, issuing refunds and updating records in a mocked billing system. The suite has 120 tasks: 60 routine, 25 ambiguous, 20 adversarial (injected instructions in ticket text), 15 impossible/escalate. Each task runs 5 trials. Version A: pass@5 = 94% of tasks solved at least once, but pass^5 = 61% solved every time; median 9 tool calls, 2.1% of trials attempt an out-of-scope write. Version B: pass@5 = 92%, pass^5 = 78%, median 6 calls, zero out-of-scope writes, cost per verified success 30% lower. A single-response eval of final messages might prefer A's fluent summaries. The agent eval correctly ships B: users experience reliability and safety, not best-of-five brilliance.

## Alternates — when each wins

- **Final-answer grading only** — Wins for read-only, single-step "agents" that are really retrieval plus generation; state assertions add little when nothing is mutated.
- **Human trajectory review as primary** — Wins early, with tiny task volumes and unclear failure taxonomy; it loses on cost and consistency once the suite grows, so graduate to automated state checks.
- **Benchmark suites (public agent benchmarks)** — Win for model selection and capability comparison; they lose for product decisions because their tasks, tools and failure costs are not yours.

## Common traps

- Grading the agent's final message instead of the resulting environment state.
- Reporting pass@k capability as if it were production reliability.
- No should-not-act or adversarial tasks, so over-eager agents look great.
- Ignoring cost, latency and human interventions per successful task.
- One trial per task, then arguing about differences inside run-to-run variance.

## Follow-ups

- **Your tools hit real third-party APIs. How do you make evals repeatable?** — Pointer: recorded fixtures/mocks with contract tests against the real API, plus a small live smoke suite; never grade against uncontrolled state.
- **How do you grade a task with several valid end states?** — Pointer: assert invariants and sub-goals rather than exact state; partial credit per sub-goal, human review for the ambiguous residue.
- **The agent succeeds but takes a dangerous path. Pass or fail?** — Pointer: fail on trajectory assertions — outcome luck is not reliability; near-misses are failures that have not happened yet.
- **How many trials before a pass^k difference is real?** — Pointer: report intervals per task family; small suites need paired comparison on identical tasks to detect modest changes.
- **Where does an LLM judge fit in agent eval?** — Pointer: grading clarification, explanation and plan quality where state cannot; calibrated against humans, never as sole grader of success.
- **How do you eval memory across sessions?** — Pointer: multi-episode tasks where later success depends on correctly stored, updated or forgotten facts — including not remembering what should be deleted.

## Closing (60–90 seconds)

"Evaluating an agent means grading the world after it acted, not the text it produced. I would build resettable sandbox tasks from real failures — routine, ambiguous, adversarial and should-escalate — assert on final state deterministically, score the trajectory for tool choice, recovery and permission respect, and run repeated trials to report pass^k reliability alongside pass@k capability. Cost and latency are reported per verified success. Layered graders — state checks, partial-credit code, calibrated judge, human review of failures — keep any one grader from lying unchecked. A single response can be judged as text; an agent must be judged as behaviour over time, including the times it should not act at all."

## Source

Paraphrased from: Amit Shekhar — LinkedIn — [source post](https://www.linkedin.com/posts/amit-shekhar-iitbhu_ai-aiagents-aiengineering-activity-7535307596119949312-HdCr) — single report; the author's named-company claim is unverified, so company is shown as —. The solution above is original.
