---
title: MCP tool server design
group: AI Engineering
order: 55
---
# MCP tool server design

> Category: Agents / MCP · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Build an MCP server exposing internal tools to agents. Auth, schema design, versioning, safety.

## Solution

### Points

- Tool schemas: narrow, typed, descriptive; error messages the model can act on; idempotent writes with keys.
- Auth: delegated user identity, per-tool scopes, audit log; server enforces permissions, never trusts model claims.
- Versioning: backward-compatible schema evolution, deprecation notices, contract tests with recorded agent traces.
- Safety: rate limits, output size caps, untrusted tool output labelling, injection tests.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is tools as a product API for models.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Agent -> MCP client -> [MCP server: narrow, typed,
                        descriptive tool schemas]
                              |
        Delegated user identity + per-tool scopes
        Server enforces permissions, never trusts
        model claims; audit log every call
                              |
                              v
                    Internal tools / systems
Writes idempotent (keys); errors model can act on
Versioning: compatible evolution, contract tests
Safety: rate limits, output caps, injection tests
```

## Deep dive — derivations, edge cases and decision rules

MCP separates three roles — host (the application), client (one per server connection), and server (exposing tools, resources, prompts) — speaking JSON-RPC 2.0 over stdio for local servers or streamable HTTP for remote ones. The mechanics that matter for design: the client discovers tools via `tools/list`, each tool carrying a name, description, and JSON Schema `inputSchema` (plus optional `outputSchema` and annotations such as read-only/destructive hints); the model selects a tool, the host issues `tools/call`, and results return as content blocks, with tool-level errors flagged `isError` so the model can react, distinct from protocol errors. Two derivations follow. First, schema surface is attack and error surface: every tool description is prompt text the model reads on every request, so schema overhead per call is

$$N \times d\ \text{input tokens}$$ and dilute selection accuracy as similar tools compete. Keeping 40 tools of 150 tokens each burns 6,000 tokens per turn before the user speaks; tool selection errors rise measurably once overlapping tools exceed what descriptions can disambiguate. Hence narrow, few, verb-noun tools with enums instead of free strings — the schema is a constrained-decoding-like prior over arguments. Second, authorisation cannot ride on the model's say-so: the server must authenticate the *delegated user identity* (OAuth bearer token for remote servers, OS-level trust for local stdio) and enforce per-tool scopes server-side, because a prompt-injected model will happily claim any identity. Annotations like `readOnlyHint` are hints from the server, explicitly untrusted unless the server is; the host's consent policy and the server's scope check are the enforcement points. Tool output is untrusted input to the model — a tool returning web content or ticket text is an indirect-injection channel — so label provenance, cap output size, and strip instruction-like content where feasible.

**Hypothetical worked example.** Internal tools: search tickets, get ticket, update ticket, refund payment, export data. Suppose the agent makes 8 tool calls per task and the server exposes all 40 company tools at ~150 schema tokens each: schema overhead $= 6{,}000$ tokens/turn $\times$ 8 turns $= 48{,}000$ input tokens per task, likely exceeding the actual work tokens. Scoping per task type to 6 relevant tools cuts this to $900 \times 8 = 7{,}200$, an 85% reduction, and typically improves selection accuracy as a side effect — the crossover is stark enough that dynamic tool filtering (retrieve top-$k$ tools by task embedding) pays for itself once the catalogue exceeds ~15 tools. Safety sizing: if refund is capped at USD 500 per call by server-side policy and rate-limited to 5/hour/user, worst-case injected-refund exposure is bounded at USD 2,500/hour/user regardless of model behaviour; without server caps, exposure is whatever the payment API allows. That bound — computed from server policy alone, assuming a fully compromised model — is the number to present to security reviewers.

**Edge cases and probes.** Versioning: adding optional fields is backward-compatible; renaming a tool or tightening an enum breaks recorded traces and fine-tuned behaviour, so version tools (`refund_payment_v2`), run contract tests replaying recorded agent traces against new schemas, and deprecate with overlap windows. Error design: "invalid status: use one of open/pending/closed" lets the model self-correct in one step; a bare 400 causes retry loops — errors are part of the API for a model consumer. Idempotency: write tools accept an idempotency key the host generates per intended action, so model retries and transport retries do not double-refund. Confused deputy: the server must not use its own broad service credentials to fetch data the delegating user cannot see; propagate user identity to downstream ACL checks. Local stdio servers run with the user's full OS privileges — installing an untrusted MCP server is running untrusted code, so allowlist and sandbox. Output caps: a `search` tool returning 200 full documents blows context and cost; return ranked snippets with ids and a `get` tool for detail, paginating by cursor.

**Decision rules.** Expose the smallest tool set per task; if catalogue exceeds ~15 tools, implement retrieval-based tool filtering and measure selection accuracy on a trace suite. Every write tool: server-side scope check, amount/rate caps, idempotency key, audit log with user, tool, args hash, and result — no exceptions for "internal only". Treat all tool output as untrusted: size-cap (e.g. 8k tokens), provenance-label, and include injection payloads in tool results in your eval suite. Gate schema changes on contract tests over recorded traces; any breaking change ships as a new tool version with a deprecation date. Require human consent in the host for destructive-annotated tools above a value threshold, with the threshold set by worst-case exposure maths, not vibes.

### Sources

- Model Context Protocol specification, Tools: https://modelcontextprotocol.io/specification/2025-11-25/server/tools#structured-content
- OWASP, Top 10 for Large Language Model Applications: https://owasp.org/projects/top-10-for-large-language-model-applications?tab=example

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

tools as a product API for models

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to tools as a product API for models; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Auth: delegated user identity, per-tool scopes, audit log; server enforces permissions, never trusts model claims. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Versioning: backward-compatible schema evolution, deprecation notices, contract tests with recorded agent traces. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around tools as a product API for models: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on tools as a product API for models.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “MCP tool server design”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is tools as a product API for models. I would start by tool schemas: narrow, typed, descriptive; error messages the model can act on; idempotent writes with keys. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
