---
title: 'Deploy NL analytics for bank executives reconciling to regulatory reporting inside their cloud'
group: Forward Deployed Engineering
order: 269
---
# Deploy NL analytics for bank executives reconciling to regulatory reporting inside their cloud

> Category: Forward deployed engineering / regulated analytics deployment · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; worked numbers are hypothetical and labelled as such.

## Prompt

A bank wants executives asking questions in natural language over governed finance data, but every number must reconcile to regulatory reporting and no data may leave their cloud. You are the forward deployed engineer. What do you model first, what do you refuse to automate, how do identity, audit and human sign-off work, how do you handle freshness and restatements, and what are pilot success criteria and handover terms?

## Angle

reconciliation is the product; the agent earns scope metric by metric

## Model solution — key points

- Start from regulatory reporting definitions, not executive wish lists: inventory the governed finance metrics, their regulatory lineage, owners and reconciliation process. Model first the small set of executive questions that map exactly onto reported metrics; everything else is explicitly out of scope until it can reconcile.
- Deploy inside their cloud boundary: agent, semantic layer, caches, logs and eval sets in the bank's account/VPC with their identity provider, key management and egress controls. Platform vendor receives only agreed, reviewed telemetry; model access via their approved endpoint or in-boundary deployment per policy.
- Identity and access: server-resolved executive identity and entitlements from bank IdP, row/column security enforced as predicates in compilation, least-privilege service accounts per data domain, break-glass and access-review processes owned by the bank. The model never supplies identity or filters.
- Reconciliation by construction: certified answers compile from the same governed definitions and vintages as regulatory reporting; evidence bundle cites definition version, data vintage, as-of and lineage; automated reconciliation checks compare copilot answers against reporting outputs on a schedule, with breaks halting certified serving for affected metrics.
- Refuse to automate: causal explanations of movements, forward-looking statements, unmodelled ad-hoc finance questions presented as certified, and any answer over data whose quality gates or freshness SLAs failed. Exploratory mode, if allowed at all, is watermarked, access-scoped and excluded from executive packs.
- Human sign-off workflow: analyst review queue for material or novel conclusions, definition-change approval by finance owners, correction and retraction process for wrong answers with affected-answer flagging. Executives see sign-off state; unsigned analysis never wears certified clothing.
- Freshness and restatements: reporting calendar drives vintages (preliminary, revised, final); answers cite vintage, restatements invalidate caches and notify subscribers, prior vintages remain reproducible for audit. Late data gates certified answers rather than labelling around them.
- Pilot and handover: one executive group, fixed metric set, success criteria agreed in writing — reconciliation break rate zero for certified metrics, sampled answer correctness, audit completeness, latency and cost inside boundary. Handover includes definition ownership, eval sets, runbooks, kill switch and upgrade process the bank controls.

## Diagram

```text
Bank IdP identity -> entitlements + access scope (in-boundary)
        |
        v
Regulatory definitions + vintages -> semantic layer (bank-owned)
        |
        v
Agent in bank cloud: structured query, compile, validate
        |
        v
Reconciliation checks vs regulatory reporting outputs
        |
        v
Evidence bundle + sign-off state -> executive answer
        |
        v
Audit, correction/retraction, kill switch, handover runbooks
```

## Worked example

Hypothetical worked example (illustrative numbers only). Pilot scope (hypothetical): 18 certified finance metrics for 25 executives, definitions lifted from regulatory reporting with finance owners signing each one. Reconciliation harness runs nightly: copilot answers for a fixed question set compared with reporting outputs; tolerance zero for certified metrics. In week three (hypothetical), a restated vintage changes one metric; cache invalidation by vintage, subscriber notice and reproducible prior answers prevent executives quoting superseded figures, and the incident becomes the trust-building story in the steering committee. Hypothetical pilot exit: zero reconciliation breaks over the final month, 100% audit completeness on sampled answers, analyst sign-off median under four hours for material conclusions, and a handover plan where bank staff own definitions and evals before scope expands to a second function.

## Alternates

- **Analyst-assist only, no executive self-service.** Copilot drafts, analysts verify and send; lowest regulatory risk, slower executive value. Credible phase one while definitions are modelled.
- **Certified packs with NL filters.** Fixed governed reports, natural language only for filtering/slicing; minimal agent risk, limited question range.
- **Vendor-cloud with data sharing.** Faster vendor iteration; usually unacceptable under bank data-residency and egress policy. Name it, then design in-boundary.

## Traps

- Modelling executive wish-list metrics before regulatory definitions reconcile.
- Exploratory answers visually identical to certified reconciled ones.
- Logs, traces or eval sets leaving the boundary as vendor telemetry.
- Causal or forward-looking narration over finance movements.
- Restatements overwriting vintages so audit cannot reproduce past answers.
- Pilot success defined by executive enthusiasm instead of reconciliation breaks.

## Follow-ups

**1. What do you model first?**
Metrics that map exactly to regulatory reporting with owners and lineage, ordered by executive demand; the rest waits for reconciliation paths.

**2. What do you refuse to automate?**
Causal/forward-looking claims, unmodelled certified answers, answers over failed quality/freshness gates, unsigned material conclusions.

**3. How does reconciliation actually work?**
Same definitions and vintages as reporting, scheduled answer-vs-report comparison, zero tolerance for certified metrics, breaks halt serving.

**4. Data must not leave their cloud — including logs?**
Everything in-boundary: agent, cache, logs, evals; vendor telemetry only agreed aggregates after bank review; egress controls tested.

**5. Restatement after executives saw a number?**
New vintage, cache invalidation, subscriber notice with old/new values, prior answer reproducible, correction process owned by finance.

**6. Pilot success and handover criteria?**
Zero reconciliation breaks, sampled correctness and audit completeness, sign-off latency, bank-owned definitions/evals/runbooks and kill switch before expansion.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Regulatory-first modelling scope | 20 |
| In-boundary deployment and identity | 20 |
| Reconciliation by construction | 20 |
| Refusals, sign-off and correction process | 15 |
| Freshness, vintages and restatements | 10 |
| Pilot criteria and handover | 15 |

## Closing

In a bank, the copilot's job is not to answer more questions; it is to answer a governed set of questions with numbers that reconcile to regulatory reporting, inside the bank's cloud, with audit and sign-off executives and regulators can inspect. I would model reporting definitions first, refuse causal and unmodelled certified answers, gate on freshness and vintages, and judge the pilot on reconciliation breaks rather than applause. Scope expands only as reconciliation proves out — that sequence is what makes natural-language analytics deployable where wrong numbers have consequences.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- Dr. Peter Scheinsohn, date not verified in snippet, semantic layer + MCP agent queries; counts do not imply causation — https://www.linkedin.com/posts/peter-scheinsohn_analyticsengineering-dataengineering-semanticlayer-activity-7495387784027947008-a0_6 (author claims unverified)
- Kay Iversen, date not verified in snippet, build semantics over the warehouse vs map to a governed ontology; build-vs-buy frame — https://www.linkedin.com/posts/kay-iversen-a0ba4a_ai-agents-need-a-trusted-semantic-layer-to-activity-7478442110787047425-IXy- (author claims unverified)
- Mohan Krishna M., date not verified in snippet, beyond governed data: validity, authority, confidence, materiality and action limits for agents — https://www.linkedin.com/posts/mohankrishnamannava_semanticlayer-agenticai-aianalytics-activity-7528527776019230721-2abG (author claims unverified)
- Databricks documentation, Genie Agents, trusted assets and benchmarks (primary source) — https://docs.databricks.com/aws/en/genie-agents/set-up
- Snowflake documentation, Cortex Analyst and semantic views (primary source) — https://docs.Snowflake.com/user-guide/snowflake-cortex/cortex-analyst
