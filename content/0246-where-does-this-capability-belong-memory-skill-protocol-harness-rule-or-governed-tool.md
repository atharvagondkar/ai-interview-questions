---
title: 'Where does this capability belong: memory, skill, protocol, harness rule, or governed tool?'
group: AI Product Manager
order: 246
---
# Where does this capability belong: memory, skill, protocol, harness rule, or governed tool?

> Category: Agents / harness · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent keeps failing the same way: it forgets a customer constraint, improvises a refund procedure, and once called a payments API with an amount over its limit. The team proposes putting all three fixes into the system prompt. Decide where each fix actually belongs — memory, skill, protocol, deterministic harness rule, or governed tool adapter — and defend the placement.

## Angle

Placement is the product decision: stable knowledge, reusable procedure, interaction contract, deterministic rule and external action have different owners, lifecycles and failure modes.. Strong answers separate the user outcome from the model behaviour, price the failure modes, and commit to a metric, a guardrail and a kill threshold before discussing roadmap. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Classify by nature, not convenience: stable facts/preferences -> memory (what the agent knows); reusable procedure with heuristics and success criteria -> versioned skill (how work is performed); interaction contract with users/agents/tools -> protocol (schemas, auth, retries, audit); deterministic business rule that must never be violated -> harness code outside the model; external side effect -> governed tool adapter with scoped credentials and approval.
- Apply the three failures: customer constraint is memory only if approved, sourced, expirable and retrievable at decision time — otherwise it is a data/CRM lookup tool, not a remembered guess. Refund procedure is a skill (steps, heuristics, normative constraints) plus a harness cap. Amount-over-limit must be blocked deterministically in the tool adapter/policy gate; a prompt instruction is advisory and will eventually be talked around.
- Score each placement on owner, change cadence, testability and blast radius: who edits it, how it is versioned/reviewed, what eval proves it, and what breaks if it is wrong or stale. Memory errors are silent and personal; skill errors are systematic; protocol errors break other teams; harness-rule errors block legitimate work.
- Loading discipline is part of placement: skills loaded only when relevant (progressive disclosure), memory retrieved with provenance and expiry, protocol schemas versioned — dumping everything into context every turn taxes cost, latency and attention and creates contradictions.
- Human oversight sits at the boundary the placement creates: approval before irreversible/external actions, review queue for memory writes that change future behaviour, and an audit trail naming which memory/skill/protocol/rule version produced each decision.
- Measure placement quality: repeat-failure rate per class, override rate, blocked-action precision (legitimate work wrongly stopped), stale-memory incidents, and cost per successful task before/after moving a fix out of the prompt.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / harness
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: refund-over-$500 fix split three ways — skill encodes investigation steps and tone, harness rule hard-caps autonomous refunds at $500, payments tool adapter requires human approval token above the cap and writes an idempotent ledger entry. Prompt-only version passes demos; placement version survives a persuasive user, a stale memory and a retried tool call, because no single probabilistic layer holds the money boundary.

The quantitative spine to state out loud is:

$$\text{placement score}=f(\text{owner},\text{change cadence},\text{testability},\text{blast radius})\qquad\text{hard limits}\in\text{code, never prompt}$$

Where a capability lives determines who can change it, how it is tested and what breaks when it is wrong; deterministic enforcement belongs in code, judgement in the model. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- **Prompt-only fix** — when: Only for a throwaway prototype with no external actions, no money and no persistent memory.
- **Fine-tune the behaviour in** — when: When the behaviour is high-volume, stable and measured, and you accept retraining/versioning cost — still keep hard limits in code.

## Traps

- Putting hard limits in the system prompt and calling it a guardrail — instructions are advisory, code is enforcement.
- Storing procedures in memory or facts in skills, so neither can be versioned, tested or expired properly.
- Treating a protocol (MCP/A2A) as authorisation — the contract standardises interaction; policy still decides who may do what.
- Loading every skill and memory every turn, then blaming the model for context rot the harness created.

## Follow-ups

**1. A stakeholder wants the refund cap raised for VIPs — what changes, and where?**
Policy/harness rule with segment scope, approval path and eval slice; not a prompt edit or a memory note. Show blocked-action and loss metrics per segment.

**2. How do you stop memory writes becoming an unreviewed behaviour change?**
Write policy: source, confidence, expiry, user/operator approval for behaviour-changing facts, provenance on retrieval, deletion/revocation propagation.

**3. When is the system prompt the right home after all?**
Stable role/tone/global instructions with low blast radius; anything factual, procedural, contractual or safety-critical graduates out.

**4. What metric proves placement worked?**
Repeat-failure rate by class plus cost per successful task and override/blocked-legitimate rate; pre-commit rollback if blocks hurt completion.

## Closing

So I would not fix three different failure classes in one probabilistic layer: facts to governed memory, procedure to a versioned skill, contracts to protocols, hard rules to harness code, and side effects behind governed tools — then measure repeat failures per class.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: Cal ALE seed post (seed summary, ~2026-12-28; practice-style, derived; not claimed as asked) + Suresh Rajashekaraiah harnessing post — https://lnkd.in/p/dkybQG68
