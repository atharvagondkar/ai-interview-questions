---
title: MCP connectors into customer systems
group: Forward Deployed PM
order: 87
---
# MCP connectors into customer systems

> Category: Agents / integration · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer wants your agent connected via MCP to their internal tools. Design scope, permissions and rollout.

## Solution

### Points

- Inventory tools by read/write and data sensitivity; start read-only, writes behind approval.
- Identity: agent acts as the user (delegated auth), scoped tokens, per-tool allowlist, rate limits, full audit.
- Testing: sandbox tenant, negative permission tests, prompt-injection via tool outputs treated as untrusted data.
- Rollout per team with usage/error dashboards; kill switch per connector.

### Structure

- Diagnose before prescribing: separate buyer, sponsor, operators and IT/security — the crux is tool access = privilege; scope it like an employee.
- Quantify the account outcome (hours, cost, revenue, risk) and the baseline you will be judged against.
- Scope a wedge deployment that can show value in weeks, with explicit out-of-scope lines.
- Adoption plan: workflow fit, champions, training, comms, and how usage is measured per team.
- Trust and control: permissions, evals on the customer's own data, refusal/escalation behaviour, audit.
- Commercial path: success criteria, expansion trigger, renewal risk, and the feedback loop to core product.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer internal tools (inventory by read/write + sensitivity)
                        |
                        v
MCP connectors: start read-only; writes behind approval
                        |
                        v
Agent acts as the user: delegated auth, scoped tokens
per-tool allowlist | rate limits | full audit log
                        |
                        v
Sandbox tenant tests + negative permission tests
tool outputs = untrusted data (injection risk)
                        |
                        v
Roll out per team; dashboards; kill switch per connector
```

## Deep dive — derivations, edge cases and decision rules

An MCP connector converts model output into privileged action, so risk scales with the tool's blast radius, not with how friendly the demo feels. Score each tool by expected loss: $L = q \cdot s \cdot v$, where $q$ is the probability per period that the agent invokes it wrongly or is manipulated into invoking it, $s$ the scope of records or systems reachable with the granted credential, and $v$ the value or harm per affected record. Read-only tools still carry exfiltration risk through $s$: a search tool over all tickets can leak salary or legal data into a summary even though it never writes. Delegated identity shrinks $s$ to what the requesting user could already see, which is the single strongest control; a shared service account maximises $s$ and destroys per-user audit. Prompt injection via tool outputs raises $q$, because retrieved tickets, documents, and web pages are untrusted input that can contain instructions; treat tool results as data, enforce allowlists outside the model, and require human approval where $v$ is irreversible — payments, deletions, external messages, permission changes.

$$L_{\text{tool}} = q \cdot s \cdot v, \qquad L_{\text{portfolio}} = \sum_{\text{tools}} L_{\text{tool}} \;\; \text{only if failures are independent}$$

That independence caveat matters: one compromised credential or one injection that chains tools correlates losses, so portfolio risk is worse than the sum suggests.

**Hypothetical sensitivity (invented numbers, distinct from the example above).** Suppose a ticket-update tool is called 20,000 times monthly, wrong-write probability $q=0.002$ per call, and each wrong write costs ₹3,500 in correction and customer impact. Expected monthly loss is $20{,}000 \times 0.002 \times 3{,}500 =$ ₹1.4 lakh. Adding approval for status changes to closed adds 40 seconds of human time at ₹12/second on 15% of calls: $20{,}000 \times 0.15 \times 40 \times 12 =$ ₹14.4 lakh monthly — far more than the loss it prevents unless approval cuts $q$ dramatically. Break-even: approval pays only if it prevents ₹14.4 lakh of harm, requiring per-incident cost above $14{,}40{,}000/(20{,}000 \times 0.002)=$ ₹36,000. So approve selectively: irreversible or high-value writes get human gates; routine reversible writes get validation, idempotency keys, and undo. Sensitivity flips for a payments tool where $v$ is ₹2 lakh per error — there, approval is obviously cheap.

Edge cases interviewers probe: tool descriptions themselves can be poisoned by a malicious or compromised MCP server, so pin server versions and review description changes like code; OAuth tokens must be audience-scoped per server, never forwarded downstream; rate limits protect the customer's system from agent loops, and circuit breakers stop retry storms; audit logs need user, tool, arguments hash, and result, retained per the customer's policy; a connector that works in sandbox may hit different permission models in production, so negative tests — user without access must get nothing — are release gates, not nice-to-haves.

Design tool schemas as a safety surface: narrow parameters with enums instead of free text where possible, server-side validation that rejects out-of-range amounts or record counts regardless of what the model requests, and dry-run modes that return a preview diff before any write commits. Scope OAuth grants per tool rather than per server, so revoking one dangerous capability does not break harmless reads. During rollout, review a daily sample of tool calls with the customer's security contact for the first fortnight; that shared scrutiny catches misuse patterns and builds the trust needed to expand scope later.

Decision rules: if a tool writes externally or moves money, then require approval and idempotency before any pilot; if delegated user identity is unavailable, then restrict the connector to read-only, low-sensitivity data or do not ship; if negative permission tests fail even once, then block rollout for that connector; if tool error rate exceeds $5\%$ in a team pilot, then disable that connector via kill switch and debug offline; if a new tool's expected loss $L$ exceeds the workflow's monthly value, then narrow its scope until the inequality reverses.

### Sources

- [Model Context Protocol specification (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)

## Rubric

- **Account diagnosis (buyer vs operator vs IT)** — 25 pts
- **Wedge scope & success criteria** — 20 pts
- **Adoption & change management** — 20 pts
- **Trust: permissions, evals, guardrails** — 15 pts
- **Commercial path & stakeholder handling** — 10 pts
- **Structure & communication** — 10 pts

## Angle

tool access = privilege; scope it like an employee

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to tool access = privilege; scope it like an employee; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Identity: agent acts as the user (delegated auth), scoped tokens, per-tool allowlist, rate limits, full audit. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Testing: sandbox tenant, negative permission tests, prompt-injection via tool outputs treated as untrusted data. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around tool access = privilege; scope it like an employee: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Services-heavy concierge deployment first

#### When

Wins when the workflow is still being discovered: humans + product together prove tool access = privilege; scope it like an employee and generate the eval set; productise the repeated steps after.
#### Title

Platform/configurable rollout instead of bespoke build

#### When

Wins when several accounts share the pattern and bespoke work would not generalise; bespoke wins for a lighthouse account whose logo/workflow unlocks the segment.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “MCP connectors into customer systems”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is tool access = privilege; scope it like an employee. I would start by inventory tools by read/write and data sensitivity; start read-only, writes behind approval. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
