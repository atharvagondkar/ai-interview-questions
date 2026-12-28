---
title: MCP integration with legacy systems
group: Forward Deployed Engineering
order: 124
---
# MCP integration with legacy systems

> Category: Agents / integration · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Connect an agent via MCP to a customer's legacy ERP with no modern API. Approach?

## Solution

### Points

- Discovery: DB access, batch exports, screen-scraping last resort; find the least-bad integration surface.
- Wrapper service: typed tools, caching, rate limits to protect fragile legacy, circuit breaker.
- Writes: approval flow, idempotency, reconciliation reports vs legacy state.
- Security: service account least privilege, audit every tool call, network segmentation.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is wrap legacy safely: read first, writes guarded.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Legacy ERP (no modern API)
discovery: DB access? batch exports? screen-scraping last
                        |
                        v
Wrapper service: typed MCP tools over least-bad surface
caching | rate limits protecting fragile legacy
circuit breaker
                        |
                        v
Agent tool calls (service account, least privilege)
writes: approval flow + idempotency + reconciliation report
                        |
                        v
Audit every call; network segmentation around legacy
```

## Deep dive — derivations, edge cases and decision rules

**The legacy system sets a hard concurrency budget; queueing theory spends it.** If the ERP safely sustains $\lambda_{\max}$ requests per second and each wrapper call holds a legacy session for $W$ seconds, Little's law bounds in-flight calls at

$$L = \lambda W$$

so a slow legacy screen taking $W=4$ seconds at $\lambda=18$ requests per second already implies $L=72$ concurrent sessions — likely far beyond what a fragile ERP tolerates. The wrapper therefore shapes demand before it reaches the legacy core: caching multiplies effective capacity by $1/(1-h)$ for cache hit rate $h$, request coalescing collapses duplicate agent calls, and a token bucket caps $\lambda$ at the legacy-safe rate with explicit queueing or rejection beyond it. Retries are the hidden multiplier: with failure probability $q$ per attempt and unbounded retries, offered load inflates by $1/(1-q)$, turning a struggling ERP into a self-inflicted denial of service; bounded retries with jitter and a circuit breaker keep that multiplier near one. Writes deserve separate mathematics because a timeout is ambiguous — the write may have committed — so each write carries an idempotency key the wrapper records, and reconciliation compares intended versus actual ERP state rather than trusting acknowledgements.

**Hypothetical sensitivity (invented numbers).** Suppose 240 staff use the agent, each triggering 30 ERP reads per day: 7,200 reads daily, peaking at 3 times the average rate. Over an 8-hour day the average is 0.25 requests per second and peak is 0.75 — trivial against an 18-per-second ceiling, so reads are not the risk. Writes are: suppose 900 write actions per day, an unguarded agent error rate of 1.5%, and ₹4,000 average cost per erroneous ERP write in reversal and audit effort. Expected daily loss is $900 \times 0.015 \times 4{,}000 = ₹54{,}000$. Human approval taking 40 seconds at ₹900 per hour costs ₹10 per write, or ₹9,000 per day for all writes. Break-even error rate for approving everything is $9{,}000/(900\times4{,}000)=0.25\%$. Sensitivity: if approval is applied only to the riskiest 20% of writes where errors concentrate, cost falls to ₹1,800 per day while catching most loss — the design target is risk-tiered approval, not blanket approval.

**Probes interviewers add.** "ERP text fields contain instructions telling the agent to ignore policy?" Answer: tool results are data, never instructions; the wrapper strips or tags untrusted fields and the agent's tool permissions do not expand because a record asked nicely. "Cache serves stale inventory and the agent promises stock that is gone?" Answer: per-tool freshness classes — inventory reads bypass or use seconds-level TTL, reference data caches for hours, and every answer can cite data age. "Screen-scraping breaks when the ERP UI changes?" Answer: contract tests against a staging clone, versioned scrapers, and a degrade-to-read-only mode instead of silent garbage. "The service account can see every customer's records?" Answer: row-level scoping enforced in the wrapper per end user, because MCP tool access must not become a privilege-escalation path around ERP authorisation.

Tool granularity is a safety decision disguised as API design: one coarse tool that can update any ERP field forces the wrapper to trust model-chosen parameters, whereas narrow tools with typed, range-checked arguments shrink the blast radius of a single bad call and make approval screens intelligible to the human signing them.

**Decision rules.** If projected peak $\lambda$ exceeds 50% of the legacy-safe ceiling, then caching and coalescing ship before any new tool is added. If a write's reversal cost exceeds ₹2,000 or it touches money, stock or customer commitments, then human approval is mandatory regardless of model confidence. If circuit-breaker trips exceed 3 in a day, then the agent degrades to read-only and the legacy owner is paged. If a tool result can contain personal data beyond the requester's ERP permissions, then that tool does not launch until wrapper-side scoping is proven by tests.

### Sources

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/latest)
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/info/rfc8707)

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

wrap legacy safely: read first, writes guarded

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Discovery: DB access, batch exports, screen-scraping last resort; find the least-bad integration surface. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to wrap legacy safely: read first, writes guarded; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Wrapper service: typed tools, caching, rate limits to protect fragile legacy, circuit breaker. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Writes: approval flow, idempotency, reconciliation reports vs legacy state. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where wrap legacy safely: read first, writes guarded needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “MCP integration with legacy systems”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is wrap legacy safely: read first, writes guarded. I would start by discovery: DB access, batch exports, screen-scraping last resort; find the least-bad integration surface. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
