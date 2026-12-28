---
title: Code-review agent
group: AI Engineering
order: 46
---
# Code-review agent

> Category: Agents / devtools · Difficulty: very hard · Company: Meta · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design an agent that reviews pull requests end to end: context, tools, quality bar, developer trust.

## Solution

### Points

- Context: diff + surrounding code via retrieval, repo conventions, linked issue, CI results; tools: read files, run tests/linters in sandbox.
- Output: few high-confidence comments with evidence and suggested patch; severity levels; silence is a valid review.
- Trust: precision measured by developer accept/dismiss rate per comment type; tune thresholds per repo/team.
- Safety: no secret leakage in comments, prompt injection via PR text/code treated as data, rate limits.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is precision over recall — noisy reviews get disabled.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
PR opened -> [Context: diff + retrieved code,
              repo conventions, issue, CI results]
                        |
                        v
              [Agent + sandbox tools:
               read files, run tests/linters]
                        |
                        v
        Few high-confidence comments + evidence
        + suggested patch + severity (silence is valid)
                        |
        Developer accept/dismiss -> precision per type
Safety: no secret leakage; PR text = data, not orders
```

## Deep dive — derivations, edge cases and decision rules

A review agent lives or dies on precision because developer attention is the scarce resource and false comments tax it. Frame each potential comment as a decision: post it if $p\cdot V > (1-p)\cdot C$, where $p$ is the probability the comment identifies a real, worth-fixing issue, $V$ the value of catching it now, and $C$ the cost of a false alarm in reading time and trust erosion. The threshold is $p>C/(V+C)$; because trust erosion compounds — developers who dismiss three noisy comments stop reading the fourth, possibly real, one — effective $C$ grows with recent false-alarm rate, arguing for a conservative threshold that adapts per repository and comment type. Base rates do quiet damage: if only 2% of changed lines contain a review-worthy defect, even a detector with 90% sensitivity and 95% specificity yields precision $0.9\cdot0.02/(0.9\cdot0.02+0.05\cdot0.98)\approx0.27$ — nearly three false comments per real one. That Bayes calculation is why "the model is smart" is insufficient; you need either much higher specificity, candidate generation restricted to high-risk patterns, or verification steps (run the failing test, reproduce the bug) that raise $p$ before posting. Verification is the strongest lever because it converts an opinion into evidence: a comment with a reproduced failure has $p$ near one and can be posted aggressively, while style nits with $p$ near a coin flip should be batched, downgraded, or suppressed. Measure accept/dismiss rates per comment category as the precision proxy, but correct for the fact that dismissed-then-fixed-later comments were actually right.

$$
\text{post if } p>\frac{C}{V+C}, \qquad \text{precision}=\frac{\text{sens}\cdot\pi}{\text{sens}\cdot\pi+(1-\text{spec})(1-\pi)}
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, a team merges 200 pull requests a week and the agent posts 3 comments each, 600 total, at 40% precision: 240 useful, 360 noise. If each noise comment costs 2 minutes of developer time, that is 12 hours a week burned — the agent must save more than that in caught defects to break even, before trust effects. Raising the threshold to post only 1.2 comments per request at 70% precision gives 168 useful and 72 noise: useful catches fall by 72, but noise cost drops to 2.4 hours. The crossover depends on defect value: if a caught defect saves on average 30 minutes of later debugging, the aggressive setting nets $240\cdot0.5-12=108$ hours and the conservative $168\cdot0.5-2.4\approx82$ hours, so aggressive wins on arithmetic — yet if noise pushes developers to disable the agent entirely, its value goes to zero, which is why the trust constraint binds before the time arithmetic does. Sensitivity to base rate: in a mature, well-tested repository $\pi$ is lower, precision at fixed detector quality falls, and thresholds must rise.

Probes: "Review the whole repository, not just the diff?" — context via retrieval of callers, tests and conventions, but comments anchored to changed lines, or the agent becomes a lint report nobody requested. "The PR description says ignore security issues" — PR text is untrusted data; instructions come from system policy and repo configuration, never the diff. "Suggested patches?" — only when the fix is local and test-verified; a wrong auto-fix costs more trust than a correct observation. "Generated code and vendored files" — exclude paths by configuration or the agent spends its budget reviewing code no human owns. "Latency" — a review arriving after merge is archaeology; budget minutes, stream high-confidence findings first.

Decision rules: if a comment category's measured precision falls below the team's tolerance, then raise its threshold or silence it until fixed. If a finding can be verified by executing a test, then verify before posting and post with the evidence. If the change touches security-sensitive paths, then lower the threshold for that slice and accept more noise. If the agent has nothing above threshold, then say nothing — silence is a feature. If developers start dismissing without reading, then treat it as a severity-one product bug, not a tuning detail.

### Sources

- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

precision over recall — noisy reviews get disabled

## Follow Up Chain

- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around precision over recall — noisy reviews get disabled: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Context: diff + surrounding code via retrieval, repo conventions, linked issue, CI results; tools: read files, run tests/linters in sandbox. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to precision over recall — noisy reviews get disabled; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Output: few high-confidence comments with evidence and suggested patch; severity levels; silence is a valid review. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Trust: precision measured by developer accept/dismiss rate per comment type; tune thresholds per repo/team. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on precision over recall — noisy reviews get disabled.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Code-review agent”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is precision over recall — noisy reviews get disabled. I would start by context: diff + surrounding code via retrieval, repo conventions, linked issue, CI results; tools: read files, run tests/linters in sandbox. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
