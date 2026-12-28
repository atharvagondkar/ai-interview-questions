---
title: 'Self-improving harness with no ground-truth grader: how do you prove an edit is better?'
group: AI Product Manager
order: 233
---
# Self-improving harness with no ground-truth grader: how do you prove an edit is better?

> Category: Harness / evals / pricing · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent product improves its own harness per task (prompt, memory, tools, skills) with no ground-truth grader. As PM, how do you decide an edit is actually better, price the recursion, and show enterprise customers evidence?

## Angle

Contrastive probes without labels; evidence, drift gates, unit economics. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Mechanism: Propose harness edits → Probe variants on same task under matched conditions → Compose better harness from contrastive evidence; retained library of adopted harnesses + lessons for future tasks.
- Evidence without labels: deterministic checks (tests, schema, policy), verifier/rubric scores, trajectory comparison, human sampling; cooperative self-grading risk — grader must be independent/separate where possible.
- Promotion gate: whole-harness held-out evaluation, pinned requirements that must not regress, per-change tolerance gates compound losses — gate the composed harness, not each edit alone.
- Drift/shortcut risk: metrics beyond score — customer outcome, escalation, complaint, cost/task, rubric-leakage controls (sandbox network egress, hidden rubrics), rollback to base harness.
- Customer evidence pack: harness version diff, probe results, held-out scores, cost/latency delta, audit trail per task; component editability policy (customers edit skills/memory, guardrails locked).
- Pricing: recursion multiplies inference (parallel probes k×); package by task tier/budget cap, k=1 default, k=5 premium/hard tasks, no recursion for routine; cost per solved task as unit.
- Rollout: shadow → opt-in tenants → default with kill switch; weaker model + evolved harness vs stronger model + base as vendor-negotiation lever, measured not claimed.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Harness / evals / pricing
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: k=5 parallel probes cost 4.6× base task inference, held-out success +6pts on hard coding tasks, +0.5pts routine. Pricing: routine tasks k=0/1 included, hard-task tier charges per solved task with budget cap; enterprise evidence shows pinned security checks never regressed across 300 held-out tasks. Shortcut drift alert: score up but human escalation up → auto-rollback.

The quantitative spine to state out loud is:

$$\text{cost per successful task}=\frac{\text{inference}+\text{tools}+\text{retries}+\text{eval}+\text{human review}}{\text{successful tasks}}$$

The denominator is verified successes, not requests: a cheaper request that fails more often, retries, or escalates to a human can raise true unit cost while every per-token chart improves. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Fixed harness + stronger model', 'when': 'Predictable cost/compliance; when tasks are routine or grader absence makes drift unacceptable.'}
- {'title': 'Offline harness optimisation only', 'when': 'Evolve on eval suite, ship versioned harness; no per-task recursion cost/risk.'}

## Traps

- Self-grading by same model/harness as proof.
- Benchmark gains quoted without cost multiplier or intervals.
- Customer-editable guardrails.
- Rubric reachable by executor (leakage) inflating scores.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on contrastive probes without labels; evidence, drift gates, unit economics. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Mechanism: Propose harness edits → Probe variants on same task under matched conditions → Compose better harness from contrastive evidence; retained library of adopted harnesses + lessons for future tasks.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Evidence without labels: deterministic checks (tests, schema, policy), verifier/rubric scores, trajectory comparison, human sampling; cooperative self-grading risk — grader must be independent/separate where possible. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Pricing: recursion multiplies inference (parallel probes k×); package by task tier/budget cap, k=1 default, k=5 premium/hard tasks, no recursion for routine; cost per solved task as unit.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Promotion gate: whole-harness held-out evaluation, pinned requirements that must not regress, per-change tolerance gates compound losses — gate the composed harness, not each edit alone. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Drift/shortcut risk: metrics beyond score — customer outcome, escalation, complaint, cost/task, rubric-leakage controls (sandbox network egress, hidden rubrics), rollback to base harness.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around contrastive probes without labels; evidence, drift gates, unit economics: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Prove improvement with independent checks and held-out gates, price recursion by solved task, and give customers a versioned evidence pack — not a benchmark screenshot.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Sumanth P — Harness² seed post (practice-style; primary repo/paper verified in sweep, gains author-reported) — https://lnkd.in/p/dhwGVMz4
