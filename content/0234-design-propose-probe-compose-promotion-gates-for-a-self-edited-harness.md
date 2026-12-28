---
title: 'Design Propose-Probe-Compose promotion gates for a self-edited harness'
group: AI Engineering
order: 234
---
# Design Propose-Probe-Compose promotion gates for a self-edited harness

> Category: Harness engineering · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Design the engineering system for recursive harness improvement: invariant vs domain edits, matched probes, composition rule, regression pinning, sandboxing and library pruning.

## Angle

Contrastive composition without labels; whole-harness held-out gate. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Editable components versioned as files: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins; every candidate is a diff with provenance.
- Propose: invariant edits (general reliability) vs domain edits (task-specific) generated separately; guardrail components locked or higher approval.
- Probe: matched conditions — same task, model, budget, tools, seeds where feasible; parallel wider vs sequential deeper chosen by budget/latency; sandbox egress restricted, rubrics hidden, spend tracked per probe.
- Compose: contrastive evidence across variants, not single-run winner; require margin over noise (repeated probes/intervals), reject edits that win by shortcut/spec exploit.
- Promotion: pinned requirements (solved checks must stay solved), whole-harness held-out suite, regression budget, canary + rollback; per-change gates alone compound losses.
- Library: store adopted harness + evidence + lessons (when/why), retrieve by task similarity, prune stale/poisoned lessons, expiry and revalidation; execution harness resets to base, improvement library persists.
- Observability: cost/probe, cache reuse correctness when inputs change, selection bias in candidate screening, drift metrics.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Harness engineering
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 10 candidates (5 invariant, 5 domain) probed k=5 parallel; candidate C wins task score +8 but fails pinned security check and held-out suite -3 → rejected despite task win. Composed harness from A+B passes pinned set, held-out +4 with interval excluding 0, canaried at 5% with rollback. Library entry stores diff, evidence, task class, expiry 90 days.

The quantitative spine to state out loud is:

$$\text{value of recursion}=\frac{\Delta\text{success rate}\times\text{value per success}}{\text{probe inference}+\text{latency cost}+\text{review cost}}$$

Each probe fan-out multiplies inference per task, so recursion must buy measured success — on held-out tasks — worth more than its token, latency and review bill. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Sequential recursion only', 'when': 'Lower parallelism cost, deeper refinement; slower, path-dependent.'}
- {'title': 'Human-authored harness versions', 'when': 'Regulated/stable tasks; slower adaptation, clearer accountability.'}

## Traps

- Winner-picking on single noisy probe.
- Executor network access to rubrics/answers.
- Library lessons never pruned/revalidated.
- Guardrails editable by same loop they constrain.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on contrastive composition without labels; whole-harness held-out gate. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Editable components versioned as files: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins; every candidate is a diff with provenance.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Propose: invariant edits (general reliability) vs domain edits (task-specific) generated separately; guardrail components locked or higher approval. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Library: store adopted harness + evidence + lessons (when/why), retrieve by task similarity, prune stale/poisoned lessons, expiry and revalidation; execution harness resets to base, improvement library persists.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Probe: matched conditions — same task, model, budget, tools, seeds where feasible; parallel wider vs sequential deeper chosen by budget/latency; sandbox egress restricted, rubrics hidden, spend tracked per probe. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Compose: contrastive evidence across variants, not single-run winner; require margin over noise (repeated probes/intervals), reject edits that win by shortcut/spec exploit.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around contrastive composition without labels; whole-harness held-out gate: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Gate the composed harness on held-out + pinned requirements, sandbox probes against leakage, and treat the lesson library as production data with provenance and expiry.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Sumanth P Harness² seed; Anthony Alcaraz promotion-gate critique (practice-style) — https://lnkd.in/p/dhwGVMz4
