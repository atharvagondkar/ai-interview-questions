---
title: 'Design a production agent the 12-factor way: what do you own, what does the framework own?'
group: AI Engineering
order: 250
---
# Design a production agent the 12-factor way: what do you own, what does the framework own?

> Category: Agents / harness · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your team built a support agent on an agent framework: one big prompt, 40 tools, framework-managed memory and loop. It demos well and fails unpredictably in production. Redesign it using 12-factor agent principles: where do deterministic workflows end and LLM steps begin, and what exactly do you take ownership of?

## Angle

Reliable agents are mostly ordinary software: own prompts, context construction, control flow and state; shrink the agent to small focused steps inside deterministic workflows.. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Start from the failure shape: one open-ended loop with 40 tools maximises context pollution, tool-selection error and unrecoverable state. Production pattern is micro-agents (roughly 3-10 steps) for bounded decisions inside a deterministic workflow that owns sequencing, retries and side effects.
- Own your prompts: hand-written, versioned, tested like code — not framework-generated templates you cannot diff. Own your context window: explicit construction of what the model sees each step (state summary, relevant records, error history), not raw message-history accumulation.
- Tools are just structured outputs: model emits JSON, deterministic code validates and executes. That gives schema validation, authorisation, idempotency and audit at the boundary — the model proposes, code disposes.
- Unify execution and business state; make the agent a stateless reducer over explicit state so any step can be replayed, paused and resumed via simple APIs (launch/pause/resume with a state ID). Framework-hidden state is undebuggable state.
- Contact humans with tool calls: approval/clarification is a first-class tool with structured payloads, meeting users in Slack/email/ticket — not a free-text 'please advise' that stalls the loop.
- Compact errors into context: failed tool calls return compressed, actionable error summaries so the next step can self-correct without flooding the window; cap retries with stop conditions and escalation.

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

Worked example: refund agent split into deterministic intake (identity, order lookup, policy checks in code), one micro-agent step that classifies the request and drafts a resolution as JSON, deterministic execution with amount caps and approval tool above threshold, state persisted per ticket so a paused case resumes after human reply. Same model, radically smaller blast radius; every failure localises to one step with its exact context logged.

The quantitative spine to state out loud is:

$$\text{agent}=\text{stateless reducer}(\text{explicit state},\text{event})\rightarrow(\text{next state},\text{structured action})$$

Reliable agents are mostly deterministic software: small LLM steps inside workflows that own sequencing, state and side effects, so every failure localises and replays. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- **Full framework agent** — when: Throwaway prototype, no side effects, speed over reliability.
- **Pure workflow, no LLM step** — when: Decision tree is fully mappable; cheapest and most reliable.

## Traps

- Adding more tools/prompt text to fix reliability — the fix is subtraction and ownership, not capability.
- Letting the framework own context construction and state, then being unable to reproduce a failure.
- Treating tool calling as magic instead of JSON + validated deterministic code.
- One general agent for every workflow instead of small agents at decision points.

## Follow-ups

**1. When is a framework still the right choice?**
When it gives you pause/resume, state inspection and context control without hiding them; evaluate frameworks against the 12 factors as a checklist, keep exit cost low.

**2. How do you test a stateless-reducer agent?**
Golden state->action cases per step, replay of production trajectories, contract tests on tool JSON; determinism of everything except the model step.

**3. What metric proves the redesign worked?**
Task success, human interventions per task, cost/latency per success, and failure localisation time — before/after on the same eval set.

## Closing

So I would invert the design: deterministic workflow owns sequencing, state and side effects; small LLM steps own only bounded judgement, with prompts, context and control flow explicitly mine — that is what makes it debuggable, resumable and safe to ship.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: Dex Horthy, 12-Factor Agents (AI Engineer World's Fair 2025), via Himanshu Gupta's 8-day list (practice-style, derived; not claimed as asked) — https://www.youtube.com/watch?v=8kMaTybvDUw
