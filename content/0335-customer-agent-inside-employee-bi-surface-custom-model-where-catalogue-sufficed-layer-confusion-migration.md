---
title: 'Your team built the customer-facing agent inside the employee BI surface and trained a custom model where a catalogue model sufficed — diagnose the layer confusion and migrate without downtime'
group: Latest — Dec 2026 update
order: 335
---

# Your team built the customer-facing agent inside the employee BI surface and trained a custom model where a catalogue model sufficed — diagnose the layer confusion and migrate without downtime

> Category: AI Engineering / AWS layer confusion and migration · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Triggered by a practitioner seed post (Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH) and the AWS decision-guide layering it repackages: ready-to-use assistants (AWS Quick, Kiro) → build apps/agents (Amazon Bedrock, Bedrock AgentCore) → host/customize/train yourself (SageMaker AI, HyperPod, self-managed). Current names/status taught here: **AWS Quick** (renamed 2026-11-09; formerly Quick Suite, evolved from QuickSight, BI now AWS Quick Sight; successor path for Q Business, closed to new customers 2026-07-31), **Amazon SageMaker AI** (renamed 2024-12-03), Bedrock Agents Classic closed to new customers 2026-07-30 (new agents → AgentCore, 13 modular services in current docs), SageMaker Model Monitor closed to new customers 2026-07-30. Numbers below are labelled hypotheticals.

## Prompt

An audit finds two layer mistakes in production. (1) The customer-facing support agent was built inside the employee analytics/BI surface because it was fast to demo: customer traffic now runs through employee identity, internal data indexes and a surface with no customer-grade API, versioning or tenant isolation. (2) A second team trained and hosts a custom model for a summarisation job a catalogue foundation model plus RAG would have covered, and pays endpoint instance-hours for spiky traffic. Diagnose both confusions, design the target composition, and migrate without downtime — including what you keep, what you delete, and the gates that prove parity before cutover.

## Angle

The scored core is diagnosis plus strangler migration, not re-teaching what each AWS service is. Strong answers name the exact seam each mistake violates (user/identity, surface/channel, cost meter, ops ownership), rebuild on the correct layer (Bedrock + AgentCore for the customer agent; catalogue model + Knowledge Bases for summarisation, SageMaker AI retained only where custom ML is genuinely forced), and move traffic behind eval, shadow and canary gates with rollback. "Rewrite it properly over a weekend" and "just add guardrails to the employee surface" both fail.

## Diagnosis — what layer confusion actually breaks

- **Wrong user, wrong identity.** The employee surface (AWS Quick) assumes internal SSO, employee data permissions and BI row-level security. Customers are not employees: per-customer authorisation, tenant isolation, abuse/rate controls and consent do not exist in that identity model, and internal indexes (Quick Index over internal sources) are now one prompt away from external traffic. This is a security boundary violation, not a UX preference.
- **Wrong surface, wrong contract.** A BI/workplace surface offers dashboards, Research/Flows/Automate for staff — not a versioned customer API, session isolation per customer, deterministic tool policy, or production agent observability/evaluations. You cannot canary, roll back or SLO a customer product on a surface designed for employees.
- **Wrong meter, wrong ownership.** The custom summarisation model bills SageMaker endpoint instance-hours through idle, spiky traffic and needs an MLOps owner (retraining, drift, endpoint patching — and Model Monitor is closed to new customers, so the monitoring story must be rebuilt anyway), while Bedrock on-demand is per-token with no idle cost and model swaps are a configuration change. Fine-tuning was never SageMaker-only — Bedrock customization/Custom Model Import existed — so "we needed to tune" does not justify the descent without an eval showing catalogue + RAG failing.
- **What is not broken.** The prompts, retrieved content, tool definitions, eval cases and the employees' genuine analytics use of Quick are assets. Migration extracts and re-homes them; it does not punish the teams by deleting working knowledge, and Quick stays — for employees.

## Model solution — key points

- **Freeze and inventory before building.** Stop new customer features on the employee surface; inventory prompts, data sources and their ACLs, tools/actions the agent can take, identity paths, traffic shape, cost per conversation, and every place customer data touched internal indexes (data-exposure review with security/legal). Same for the custom model: training data, eval results vs a catalogue baseline, endpoint utilisation, owner and on-call load. No inventory, no migration plan — you would migrate the demo and strand the dependencies.
- **Target composition, layer by layer.** Customer agent: Bedrock catalogue model + Knowledge Bases (only customer-safe sources, ACL-scoped) + Guardrails, run on AgentCore — Runtime (per-session isolation), Identity (customer IdP), Gateway (order/refund APIs as MCP tools), Policy (deterministic allow/deny, Cedar-compatible), Memory, Observability/Evaluations. Summarisation: Bedrock on-demand + Knowledge Bases; delete the endpoint after parity. Employees keep AWS Quick for analytics; developers use Kiro. SageMaker AI remains available for a future genuinely-custom model — the layer is not banned, it was misapplied.
- **Strangler migration, no big bang.** Put a routing layer you control in front of customer traffic (API gateway/feature flag by customer cohort). Build the AgentCore agent beside the old surface, replay production-shaped traffic in shadow (no customer-visible replies), compare on the eval set plus live-shadow diffs, then canary 1% → 5% → 25% → 100% of cohorts with automatic rollback on error-budget burn. Sessions drain on the old path; idempotency keys on tool actions (refunds, ticket writes) so dual-running never double-executes.
- **Parity gates defined before cutover.** Quality: eval pass rate and human-rated resolution on a frozen, representative set — new path must meet or beat old within a stated margin. Safety: Guardrails/Policy test suite, PII and cross-tenant leakage probes, prompt-attack cases. Operations: p95 latency, cost per resolved conversation, tool-error rate, observability coverage (every session traced). A gate without a number and an owner is a hope; each canary step names its promote/rollback thresholds in advance.
- **Data and identity remediation is part of the migration, not an afterthought.** Remove customer traffic and data from internal indexes, rotate any credentials the employee-surface agent used, re-scope tool permissions to least-privilege per customer, and verify Knowledge Base sources carry customer-safe ACLs. Audit logs from the old path are retained for the exposure review even after the surface is decommissioned for customers.
- **Custom-model exit with evidence.** Benchmark catalogue + RAG against the custom model on the frozen eval set, including cost at real traffic shape (spiky ⇒ per-token wins until sustained volume crosses break-even). If catalogue meets the bar, shadow it, canary it, then delete endpoint, training pipeline and on-call rotation — and record the trigger (volume, accuracy gap, residency, model availability) that would justify re-descending to SageMaker AI or Bedrock customization later. If it does not meet the bar, keep custom ML but fix the meter (autoscaling/serverless inference options, right-sized instances) and monitoring.
- **Decommission and prevent recurrence.** Customer path on the employee surface is switched off, not left as a fallback that reopens the identity hole; rollback after full cutover is to the previous AgentCore version, not back into Quick. Prevention: a one-page layer-selection checklist in the architecture review (user? surface? meter? owner? forcing requirement for descending?) so the next demo-speed choice gets caught before production.

$$ \text{endpoint waste} = F_{\text{instance-hours}} \times (1 - u) \qquad V^{*} = \frac{F_{\text{endpoint}}}{p_{\text{per-token/req}} - c_{\text{marginal/req}}} $$

$$ \text{canary promote iff } \Delta\text{eval} \ge -\epsilon \;\land\; \text{p95}_{\text{new}} \le \text{SLO} \;\land\; \text{cost/resolved}_{\text{new}} \le \text{budget} \;\land\; \text{leakage probes} = 0 $$

## Diagram

```text
BEFORE (layer confusion)
Customers -> employee BI surface (AWS Quick) -> internal indexes/tools
Spiky summarisation -> custom model endpoint (instance-hours, idle waste)

MIGRATION (strangler, no downtime)
Customers -> router / cohort flag --+--> old path (draining, frozen)
                                     +--> shadow -> canary 1/5/25/100%
                                          AgentCore Runtime/Identity/
                                          Gateway/Policy/Memory/Evals
                                          Bedrock model + KB + Guardrails
Summarisation -> Bedrock on-demand + Knowledge Bases (endpoint deleted
                 after parity gates; SageMaker kept for true custom ML)
Employees ----> AWS Quick (unchanged, internal only)
Rollback: previous AgentCore version -- never back into employee surface
```

## Worked example

Hypothetical, labelled: customer agent serves 60k conversations/month through the employee surface; inventory finds 3 internal data sources indexed that customers must never reach and refund actions running under a shared employee credential. Target build: AgentCore + Bedrock with ACL-scoped Knowledge Bases and per-customer Gateway authorisation. Shadow replay of 5k production-shaped conversations: eval resolution 54% new vs 52% old, zero leakage probes passed on the new path (old path fails 11). Canary 1% for 48h, then 5/25/100% weekly, rollback armed on p95 or tool-error thresholds; sessions drain, refund idempotency keys prevent double execution during dual-run. Summarisation: endpoint utilisation $u = 18\%$ on spiky traffic, hypothetical \$4.8k/month fixed versus \$1.1k/month per-token at real volume; catalogue + RAG matches the custom model within 0.4 points on the frozen eval — endpoint and pipeline deleted, MLOps on-call retired, re-descent trigger documented at sustained volume $V^{*}$ or a proven accuracy gap. Quick remains the employee analytics surface throughout; no customer ever sees downtime because the router, not the surface, owns the cutover.

## Alternates

- **Harden in place:** add guardrails, ACLs and monitoring to the employee surface and keep customers there. Rejected: identity model, tenant isolation, API/versioning and SLO contract are properties of the layer, not settings on it.
- **Big-bang rewrite:** rebuild everything and flip once. Rejected: no shadow parity evidence, no cohort rollback, and the exposure remediation gets rushed; strangler costs a router and buys proof.

## Traps

- Treating the employee-surface problem as cosmetic ("just rename it / add a disclaimer") — identity and data-boundary violations are the diagnosis.
- Migrating the agent but leaving customer data in internal indexes or shared credentials alive.
- Rolling back into the employee surface after cutover, reopening the hole the migration closed.
- Deleting the custom model on opinion instead of a frozen-eval parity benchmark — or keeping it on sunk cost after parity is proven.
- Recommending closed-to-new-customer replacements (Agents Classic for the new agent, Q Business, Model Monitor for new monitoring) or stale names (Quick Suite, standalone QuickSight, "SageMaker" for SageMaker AI).
- Quoting AgentCore as 7 services (13 in current docs) or claiming fine-tuning requires SageMaker.

## Follow-ups

- Shadow evals pass but live canary resolution drops 4 points. Promote, hold or roll back? — Pointer: pre-registered $\epsilon$, cohort/sample-size check, diff analysis on failing intents before any threshold renegotiation.
- Security finds customer PII was retrievable via the internal index for 3 months. What changes in the plan? — Pointer: exposure review, notification duties, credential rotation, log retention; migration continues but remediation leads.
- The custom model beats catalogue by 6 points on legal summaries. Now what? — Pointer: keep custom ML, fix meter/ownership, consider Bedrock customization/Custom Model Import vs SageMaker AI on evidence.
- Traffic becomes flat and 10× after a launch. Which deleted layer returns? — Pointer: break-even $V^{*}$ recalculation, provisioned throughput/endpoint descent with the forcing requirement named.
- A team proposes building the next customer agent in Kiro because "it already writes code". Diagnosis? — Pointer: developer surface vs customer runtime; Kiro builds the agent, AgentCore runs it.
- How do you stop the next demo-speed layer mistake? — Pointer: architecture-review layer checklist (user/surface/meter/owner/forcing requirement), paved-road templates per layer.

## Rubric (/100)

- Diagnosis: identity, surface-contract, meter and ownership seams named: 25
- Target composition on correct layers (Bedrock/AgentCore, Quick for employees): 20
- Strangler plan: router, shadow, canary cohorts, draining, idempotency, rollback: 25
- Parity gates with numbers (eval, leakage, latency, cost) and data/identity remediation: 20
- Custom-model exit on evidence; current names/closed-surface hygiene: 10

## Closing

Layer confusion is not a naming slip; it is the wrong identity model, surface contract and cost meter running production traffic. Diagnose the seams, rebuild on the correct layer, strangle traffic across behind parity gates — and delete the misapplied layer only when evidence, not embarrassment, says so.

## Sources

- Seed trigger: Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH — layer outline corrected/extended as labelled.
- Primary: AWS Decision Guide, Choosing a generative AI service (updated 2026-11-14). https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html
- Primary: Amazon Bedrock AgentCore overview (13 modular services). https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- Primary: AWS Quick rename and What is AWS Quick; Q Business availability change. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick · https://docs.aws.amazon.com/quick/latest/userguide/what-is.html · https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html
- Primary: SageMaker AI feature lifecycle (Model Monitor closed to new customers 2026-07-30). https://aws.amazon.com/sagemaker/ai/features
- Paired question: [AWS selection scenario](0334-standardised-on-aws-customer-support-agent-employee-analytics-copilot-custom-fraud-model.html) · Nearest existing: [GPU deployment across AWS/GCP/Azure](0060-gpu-deployment-across-aws-gcp-azure.html), [agent control tower](0249-design-the-control-tower-governing-a-fleet-of-agents-you-cannot-watch-one-by-one.html), [AI analytics copilot](0266-design-an-ai-analytics-copilot-where-dashboards-aren-t-trusted.html)
