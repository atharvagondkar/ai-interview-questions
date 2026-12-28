---
title: Tool returns garbage mid-workflow: recover without double-acting
group: Forward Deployed Engineering
order: 184
---
# Tool returns garbage mid-workflow: recover without double-acting

> Category: Agents / reliability · Difficulty: hard · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your agent at a customer calls a tool and gets back an unexpected response — wrong schema, a partial payload, or a plausible-looking but wrong value. Walk through how the workflow recovers: what do you validate, when do you retry, when do you stop and escalate, and how do you guarantee the recovery itself does not double-charge, double-send or double-write?

## Angle

Tests whether reliability is designed at the tool contract, not hoped for from the model.

## Model solution — key points

- Classify the failure before reacting: transport (timeout/5xx), contract (schema/type/enum violation), semantic (valid shape, wrong value), and business (valid but not allowed, e.g. amount over limit). Each class gets a different recovery; one generic retry loop for all four is the tell of a demo-grade system.
- Validate at the boundary, deterministically: schema + type + range + cross-field checks in code, never 'ask the LLM if this looks right'. Quarantine the raw payload with a correlation ID so the customer and you can replay exactly what arrived.
- Retry only what is safe to retry: idempotent reads and writes carrying an idempotency key, with bounded attempts, exponential backoff with jitter, and a per-tool timeout budget inside an overall workflow deadline — so retries cannot eat the user's whole latency budget.
- Make side effects exactly-once in effect: idempotency keys, dedupe table / outbox pattern, and check-before-write ('has this invoice already been sent?') so a retry after an ambiguous timeout cannot double-act. Ambiguous outcome (request may have landed) is handled by reconciliation, not blind resend.
- Degrade in a designed order: cached/last-known value labelled as stale, a narrower deterministic fallback, then human escalation with full context (inputs, tool response, what was already committed). Never silently substitute a model guess for a failed system-of-record call.
- Prove it before the customer finds it: fault-injection tests per tool (malformed, slow, duplicated, contradictory responses), evals on recovery behaviour not just happy-path accuracy, and dashboards on failure class, retry rate and escalation rate per tool.

## Worked example

Payments-adjacent agent, 2,000 actions/day. A vendor API starts returning amounts in paise instead of rupees for 40 minutes. Range + cross-field validation (amount vs invoice total, 100x jump vs history) quarantines 63 actions, zero double-sends because every send carries an idempotency key; the 63 route to a human queue with payloads attached and are cleared in one batch after the vendor fix. Without the semantic check, schema validation alone would have passed every one.

## Alternates — when each wins

- **Queue-first design** — When actions are not latency-sensitive: every tool call becomes a queued job with its own retry/DLQ, trading immediacy for auditability.
- **Read-only agent** — When write risk outweighs value early: agent recommends, human executes, until recovery metrics earn write access.

## Common traps

- Retrying non-idempotent writes — the classic way a timeout becomes a double charge.
- Using the LLM as the validator for its own tool output; validation must be deterministic code.
- Infinite or unbounded retries with no deadline, turning one sick tool into a workflow-wide outage.
- Escalating to a human with no context bundle, so the operator re-does the investigation from scratch.

## Follow-ups

- **The tool returns HTTP 200 with subtly wrong data for a week. How do you ever notice?** — Drift monitors: distribution checks on returned values vs history, reconciliation against a second source/system of record, sampled human audit; alert on shift, not just errors.
- **Retries are causing a retry storm against a struggling customer system. Fix?** — Circuit breaker per tool, jittered backoff, retry budget as % of requests, shed load to queue; coordinate rate limits with the customer's team.
- **Where does the human sit — approve every action or only exceptions?** — Risk-tier by reversibility and blast radius: auto-execute reversible/low-value, approve irreversible/high-value; tighten after incidents, loosen with evidence.
- **How do you test recovery without breaking the customer's production?** — Sandbox/contract tests, recorded-payload replay, fault injection in staging, shadow mode in prod (propose, don't act) before enabling writes.
- **The model insists the garbage response is fine and wants to proceed. Who wins?** — Deterministic guardrails win; the model proposes, code disposes. Log the disagreement as an eval case.
- **What do you log, and what must you never log at a customer site?** — Correlation IDs, failure class, decisions, latencies; never raw PII/secrets — redact at the logger, agree retention with the customer.

## Closing (60–90 seconds)

So my rule is: the model proposes, deterministic code validates, and nothing irreversible happens twice. Classify the failure, retry only what's idempotent, quarantine what doesn't validate, and escalate with context — that's how an agent survives real customer systems.

## Source

Paraphrased from: Reshma Sriraman (LinkedIn, 2026-11-10): probes from interviewing 100+ AI engineers for FDE-style roles — tool returns unexpected response, retries/timeouts — [source post](https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K)
