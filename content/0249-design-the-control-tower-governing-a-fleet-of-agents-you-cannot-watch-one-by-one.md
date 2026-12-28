---
title: 'Design the control tower: governing a fleet of agents you cannot watch one by one'
group: System Design
order: 249
---
# Design the control tower: governing a fleet of agents you cannot watch one by one

> Category: Agents / governance · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your company now runs 40 agents across support, finance and ops. Each team built its own harness. Leadership asks: who authorised each agent, what data may it use, and can we reconstruct and stop any run? Design the fleet layer above individual harnesses — registry, policy, evidence chain, review queues and kill switches — without centralising every team's workflow.

## Angle

Harness = one agent, one run; control tower = fleet over time. Policy defined centrally, enforced inside every run, evidence flows back.. Strong answers bound consistency, latency and cost explicitly, state what fails closed versus degrades, and reconcile state after partial failure at ten times the volume. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Separate planes: per-run harness enforces identity/permissions, governed tool access, context/memory policy, budgets, human checkpoints and structured traces; fleet control tower owns registry/ownership, risk policy, deployment gates, observability, review queues, cost oversight, kill switches and audit evidence.
- Registry as admission control: every agent version registered with owner, purpose, data classification, tools/permissions, model/prompt/skill/harness versions, eval evidence and autonomy level; unregistered or expired versions cannot run in production.
- Policy distribution with local enforcement: central policy compiled/versioned and pushed to harnesses, cached for control-plane outage with explicit fail-closed/fail-open rules per risk class; enforcement in the run, never dependent on a live call home for safety-critical blocks.
- Evidence chain beyond activity logs: Intent -> Authority -> Decision -> Action -> Outcome -> Value, reconstructable months later — which data, model/prompt/skill versions, policy version, approvals/interventions and tool results produced each outcome; immutable, retention- and privacy-aware.
- Human oversight as a fleet resource: risk-tiered approval/review queues with SLAs, segregation of duties (builder != approver for high-risk), override telemetry feeding evals, and escalation when queues saturate instead of silent auto-approval.
- Stop and degrade safely: per-agent/per-tool/per-tenant kill switches, budget circuit breakers, autonomy downgrade (act -> draft -> suggest), and rollback to prior registered version; game-day the kill path.
- AWS/GCP/Azure: AWS: AgentCore/Bedrock + IAM Identity Center, EventBridge, CloudTrail, DynamoDB registry, Step Functions approvals. GCP: Gemini Enterprise Agent Platform/ADK, Cloud IAM, Pub/Sub, BigQuery evidence store, Workflows. Azure: Microsoft Foundry, Entra ID, Event Grid, Cosmos DB, Logic Apps approvals. Pick one primary; policy/evidence schemas stay portable.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Agents / governance
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: finance agent attempts a payment above its registered cap at 02:00 — harness blocks deterministically from cached policy, evidence record captures intent/authority/decision, control tower alerts owner, autonomy auto-downgrades to draft-only pending review, and the same policy version is shown to have blocked two similar attempts in ops. Reconstruction takes minutes, not a fortnight of log archaeology.

The quantitative spine to state out loud is:

$$\text{placement score}=f(\text{owner},\text{change cadence},\text{testability},\text{blast radius})\qquad\text{hard limits}\in\text{code, never prompt}$$

Where a capability lives determines who can change it, how it is tested and what breaks when it is wrong; deterministic enforcement belongs in code, judgement in the model. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Deployment — AWS / GCP / Azure

AWS: AgentCore/Bedrock + IAM Identity Center, EventBridge, CloudTrail, DynamoDB registry, Step Functions approvals. GCP: Gemini Enterprise Agent Platform/ADK, Cloud IAM, Pub/Sub, BigQuery evidence store, Workflows. Azure: Microsoft Foundry, Entra ID, Event Grid, Cosmos DB, Logic Apps approvals. Pick one primary; policy/evidence schemas stay portable.

## Alternates

- **Single central agent platform** — when: When workflows are homogeneous and platform team capacity exists; faster standardisation, higher bottleneck risk.
- **Federated harnesses + thin tower** — when: When teams differ; tower owns registry/policy/evidence/stop, teams own workflow — the default at 40 agents.

## Traps

- Centralising workflows instead of policy/evidence — teams route around a bottleneck tower and shadow agents appear.
- Observability without authority: beautiful traces that cannot answer who authorised the agent or stop it.
- Fail-open on control-plane outage for money/irreversible actions.
- Approval queues with no SLA or segregation of duties, decaying into rubber stamps.

## Follow-ups

**1. Control plane down during a support surge — what still runs?**
Cached policy with risk-tiered rules: read/draft continues, irreversible/money actions fail closed; evidence buffered locally and reconciled.

**2. How do you prevent shadow agents?**
Admission via registry + identity issuance; network/tool gateways reject unregistered agent identities; discovery scans for orphan credentials.

**3. What fleet metrics go to leadership weekly?**
Runs reconstructable %, override rate, blocked-action precision, cost per successful task, queue SLA, kill-switch drills, expired registrations.

**4. Where does eval fit?**
Deployment gates per registered version plus online drift/override signals triggering re-evaluation or autonomy downgrade.

## Closing

Govern the fleet, not each workflow: registered versions, centrally defined policy enforced inside every run, an intent-to-value evidence chain, staffed review queues and a tested kill switch — that is what makes 40 agents accountable.

## Source & status

- Status: practice-style — practice-style, derived from the source post/talk; not claimed as asked at any company.
- Source: indu madan harness vs control tower post + Mark E. S. Bernard operational-controls vs governance post (practice-style, derived; not claimed as asked) — https://www.linkedin.com/posts/indu-madan-7843701b_medium-activity-7502958576496406529-vTQt
