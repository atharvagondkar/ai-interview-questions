---
title: 'Standardised on Microsoft: compose the enterprise agent platform on Foundry — GA core, preview shell, and where Agent 365 begins'
group: Latest — Dec 2026 update
order: 337
---

# Standardised on Microsoft: compose the enterprise agent platform on Foundry — GA core, preview shell, and where Agent 365 begins

> Category: AI PM / Microsoft Foundry platform composition · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Anurag Karuparti's Microsoft Foundry enterprise-agents post (https://lnkd.in/p/dRkzEWHq), whose platform-first framing is broadly real but compresses a GA core plus a large preview shell into one apparently finished platform; its newsletter subscriber claim is unverified and is not repeated as fact. Product names, GA/preview status and limits below come from Microsoft primary documentation checked 2026-12-31 — re-verify status before relying on it, because preview features move. Numbers in the worked example are labelled hypotheticals.

## Prompt

Your company is standardised on Microsoft — Azure, Microsoft 365, Entra ID — and leadership wants one enterprise agent platform this year: a customer-facing support agent, an employee copilot over internal knowledge, and governed tool access to systems of record, all under one inventory, policy and observability plane. A vendor deck shows Microsoft Foundry as the finished answer: 11,000+ models, guardrails on every request, traces that turn into evals, publish anywhere. Compose the real platform: which layers you build on Foundry, which belong to Copilot Studio / M365 Copilot, Entra Agent ID, Purview and Defender, and where Foundry governance ends and Agent 365 begins. Separate the GA core you can commit a roadmap to from the preview shell you must design around, and state what you refuse to build or promise.

## Angle

The scored core is boundary-drawing inside one vendor's estate, not Foundry-versus-AWS-versus-GCP and not re-listing the service catalogue. Foundry is where agents are built and run; it is not the enterprise-wide registry, the identity system, the data-protection plane, or the employee surface — those are Agent 365, Entra, Purview/Defender and M365 respectively, and each boundary has a different owner, licence and failure mode. Candidates who repeat the deck — 11k models as if equally deployable, "every request passes guardrails", Insights auto-generating evals — fail, because each claim collapses a scope or status qualifier that decides whether the design is shippable.

## Definitions first

- **Microsoft Foundry (build/run plane).** Renamed from Azure AI Foundry at Ignite, 18 Nov 2025 (before that, Azure AI Studio); still runs on Azure, with older URLs and resource-provider names retained. Foundry Agent Service is GA overall with preview sub-features: prompt and voice agents GA, hosted agents GA with per-session VM-isolated sandboxes, a dedicated Entra identity and endpoint per agent, scale-to-zero and VNet injection. Foundry IQ is the knowledge layer (Azure AI Search renamed Foundry IQ in Nov 2026; knowledge bases GA, several sources — remote SharePoint, Fabric Data Agent/Ontology, MCP source — preview). Toolboxes are named, versioned tool bundles behind one MCP endpoint (GA for hosted agents; check status per agent type). The model router is GA but routes across a small curated pool — tens of models, region- and version-dependent — not across the catalogue.
- **The 11,000+ model count.** Microsoft's own marketing figure for Foundry Models, and it includes the Hugging Face / managed-compute / partner-community long tail; Learn catalog material simultaneously says "over 1,900 models". Neither number means that many flagship, serverless, tool-calling, region-available, equally governed models. Catalog count is not choice quality: selection is by task eval, cost, residency and tool compatibility, and the router pool is the honest denominator for runtime routing.
- **Foundry governance (developer/platform fleet).** The surface previously called Foundry Control Plane: Manage > Fleet / Cost / Operations / Compliance in the new Foundry portal. Fleet auto-discovers supported agent types (Foundry prompt/workflow/hosted, Azure SRE Agent, Logic Apps agents, manually registered custom agents); classic agents and Azure OpenAI assistants are not supported, and shadow or third-party agents are not magically discovered. Fleet cost is an estimate requiring telemetry, not a billing record, and dollar/token budget enforcement (alert/block) is preview. Insights (GA at Ignite 2026 per roundups; verify) groups recurring trace behaviour into findings for human review — it does not automatically turn traces into evals. Trace evaluation and Agent Optimizer are separate flows, Optimizer is preview, and a human promotes any candidate; nothing auto-modifies production.
- **Agent 365 (enterprise fleet).** The enterprise registry and lifecycle control plane across platforms — IT's fleet view, distinct from Foundry governance's developer/platform view. A design that claims "enterprise-wide control" from Foundry alone, with no Agent 365 boundary, is incomplete; equally, Agent 365 does not build or run your agents. Conditional Access, ID Protection and access packages for agent identities may require Agent 365 licensing — check before promising them.
- **Identity, data and threat planes.** Entra Agent ID gives each agent a specialised service-principal identity under a blueprint; it starts with **no** resource permissions, so RBAC must be granted per downstream resource, and legacy agents on a shared project identity have no in-place upgrade. Purview (audit, DSPM for AI, DLP, labels, eDiscovery, retention) and Defender are optional, licence- and configuration-dependent integrations: Purview audit visibility is not DLP enforcement, and Defender real-time protection for Foundry agents is preview with audit mode as the default until a block rule is enabled.
- **Employee surface and publishing.** Copilot Studio / Agent Builder is the low/no-code path; publishing a Foundry agent to M365 Copilot / Teams is GA, compiles a Teams app package, and org-wide scope needs M365 admin approval. Private-network projects cannot use portal publish — they need the REST path with a scoped public Activity Protocol endpoint, because M365 requires a public-routable endpoint. "Deploy anywhere, privately, by default" is false.

$$ \text{shippable scope} = \text{GA features} \cap \text{your regions} \cap \text{your licences} \cap \text{your network posture} \qquad \text{preview features} \Rightarrow \text{feature-flag} + \text{fallback} + \text{exit} $$

$$ \text{guardrail coverage} = \frac{\text{requests on in-scope agent types with guardrails configured and enforced}}{\text{all agent requests in the estate}} \;\; \text{— never assume } = 1 $$

## Model solution — key points

- **Assign each job to its plane, then compose.** Customer support agent (external users, your product): Foundry Agent Service (hosted agent if you need custom code/framework, prompt agent if not), Foundry IQ over help-centre/policy knowledge with source status checked per connector, Toolboxes/MCP for order and refund tools, model chosen by eval with the router only inside its curated pool. Employee copilot (internal users, internal knowledge): buy the surface — M365 Copilot / Copilot Studio for low-code departmental agents, Foundry only where custom orchestration, tools or evaluation depth is a named requirement — and publish to Teams/M365 through the GA path with admin approval. Governed tool access: one Toolbox/MCP gateway pattern with per-tool allow/deny, not per-team bespoke connectors. Developers get Microsoft Agent Framework or LangGraph as named hosted paths; CrewAI and other frameworks are custom-code/protocol-library paths where you own orchestration, tools and memory — price that ownership honestly.
- **Draw the two control planes explicitly.** Foundry governance owns the developer/platform fleet: inventory of supported agents, cost visibility, operations, compliance posture for what Foundry runs. Agent 365 owns the enterprise fleet: registry and lifecycle across Foundry, Copilot Studio and third-party agents, with IT ownership. Entra Agent ID owns identity and lifecycle of each agent principal; Purview owns data classification/audit/DLP where licensed and configured; Defender owns threat detection, preview and audit-first. Write the owner, licence and escalation path per plane into the design — an unowned plane is where shadow agents live.
- **Commit the roadmap to the GA core; fence the preview shell.** GA core you can promise: Agent Service prompt/hosted agents, Toolboxes for hosted agents, model router within its pool, publish to M365/Teams, Foundry IQ knowledge bases, egress controls for hosted agents. Preview shell you design around, never on: agent content-safety guardrails (including tool-call and tool-response intervention points), Azure Policy definitions still marked preview (tool allow/deny, egress governance), Agent Optimizer, managed memory stores, cost-control budgets with blocking, Defender real-time protection, several Foundry IQ sources. Every preview dependency gets a feature flag, a non-preview fallback (app-level checks, human approval, deny-by-default tool policy in your gateway), and a contractual/SLA note that preview means no production SLA.
- **Replace universal claims with scoped enforcement ladders.** "Every request passes guardrails" is false: agent guardrails are preview, apply to Foundry Agent Service agents (not every agent registered in governance), model guardrails have exceptions (for example audio transcription), Azure Policy Audit is not Deny, Deny blocks new non-compliant create/update while existing violations need remediation, and Defender/Purview default to visibility before enforcement. The design states, per layer, what is audited, what is denied, what is blocked in real time, and what is merely reported — and measures coverage with the ratio above instead of asserting it.
- **Identity and data controls precede distribution.** Each agent gets its own Entra Agent ID with least-privilege RBAC per downstream resource before it is published anywhere; shared project identity is a migration debt with no in-place upgrade, so new agents never start there. Knowledge sources are classified and ACL-checked before Foundry IQ indexes them; Purview labels/DLP scope is confirmed against actual licences and auth configuration, not assumed. Publishing to Teams is a distribution decision gated on identity, data and eval readiness — not the demo milestone that forces the rest.
- **Observability is a pipeline you build, not a feature you inherit.** OpenTelemetry GenAI traces into Application Insights are the prerequisite for Insights findings, trace evaluation and Optimizer candidates; missing spans or content degrade all three, and sampling means not every trace is evaluated. The loop is: traces → Insights findings with evidence → human review → evaluation datasets / trace evals → Optimizer candidates (preview) → human promotion. Scheduled red teaming (AI Red Teaming Agent, PyRIT-based) is real but narrow — synthetic data, single-turn, English-only, limited regions and targets — so it complements, and never replaces, human red teaming before customer exposure.
- **Refuse list, stated in the room.** Refuse to build: a bespoke agent registry duplicating Agent 365, per-team tool connectors bypassing the Toolbox/MCP gateway, a custom employee-copilot surface competing with M365, and any "11k models" routing promise. Refuse to promise: guardrails on every request, automatic trace-to-eval conversion, enforceable FinOps budgets today (preview; fleet cost is estimated), private-by-default M365 publishing, and deterministic compliance from Purview. Each refusal names the plane that actually owns the job or the status that blocks the promise.

## Diagram

```text
Employee surface: M365 Copilot / Teams / Copilot Studio (low-code)
Customer surface: your product -> Foundry Agent Service (prompt/hosted, GA)
Build/run: Foundry IQ knowledge + Toolboxes/MCP tools + model router (small pool)
Identity: Entra Agent ID per agent, RBAC granted per resource (starts empty)
Data/threat: Purview audit/DLP (licence-scoped) + Defender (preview, audit-first)
Developer fleet: Foundry governance (Fleet/Cost/Ops/Compliance)
Enterprise fleet: Agent 365 registry/lifecycle across all platforms
Preview shell: agent guardrails, policy deny, Optimizer, memory, budgets
Rule: roadmap on GA core; preview = flag + fallback + no SLA promise
```

## Worked example

Hypothetical, labelled. A 6,000-employee insurer standardised on Microsoft wants the three workloads in two quarters. Composition chosen: support agent as a hosted agent in Foundry (custom claims tools via one Toolbox, Foundry IQ over policy documents with indexed sources only — remote SharePoint deferred as preview), employee copilot bought as M365 Copilot plus Copilot Studio for two departmental agents, one Foundry prompt agent published to Teams for IT helpdesk after admin approval. Governance: Foundry governance for the platform fleet, Agent 365 as enterprise registry (licence confirmed for Conditional Access on agent identities), Entra Agent ID per agent with per-resource RBAC, Purview audit enabled with DLP scoped to two labelled repositories, Defender in audit mode. Preview fencing: agent guardrails enabled but backed by gateway-level tool allow/deny and human approval for refund actions above a threshold; Optimizer used offline on evaluation datasets with human promotion; budget alerts (preview) paired with quota limits as the enforceable control. Coverage measured honestly: of 1.2M agent requests in the first month (hypothetical), 78% traverse in-scope Foundry agents with guardrails configured, 22% are Copilot Studio and registered third-party agents outside that scope — reported as 0.78 coverage with a remediation plan, not rounded up to "every request". The deck's three claims are answered in the steering group with the GA/preview matrix, the router-pool denominator, and the Insights→human→eval loop diagram; the platform ships on the GA core with the preview shell flagged.

## Alternates

- **Foundry for everything, including the employee surface:** one vendor surface to govern, but you rebuild M365 Copilot/Teams distribution, identity integration and low-code authoring that already exist, and departmental demand routes around you into shadow Copilot Studio agents anyway. Acceptable only where a named requirement (custom orchestration, data residency, evaluation depth) defeats the bought surface per workload.
- **Wait for the preview shell to reach GA before starting:** avoids fallback engineering, but cedes a year of GA-core value and still leaves identity, inventory and data classification — the long poles — undone. The GA core plus fenced preview dominates unless a regulator requires a preview control as a launch gate, in which case say so explicitly and re-plan around that single dependency.

## Traps

- Repeating 11,000+ models without the denominator, or implying the model router chooses among them; the router pool is tens of curated models and many catalog models are managed-compute/community, region-gated or not tool-calling-ready.
- "Every request passes guardrails": agent guardrails are preview and scoped to Foundry Agent Service agents, model guardrails have exceptions, Policy Audit is not Deny, and Defender/Purview start as visibility, not enforcement.
- Treating Insights as automatic trace-to-eval conversion, or Optimizer as auto-improving production; both need App Insights/OTel prerequisites, sampling applies, and humans review and promote.
- Claiming enterprise-wide control from Foundry governance alone while omitting Agent 365, or assuming Fleet discovers shadow/third-party/classic agents it does not support.
- Starting agents on a shared project identity and planning to "fix identity later"; Entra Agent ID starts with no permissions by design and legacy shared identity has no in-place upgrade.
- Presenting CrewAI as a first-class named adapter, or "Copilot SDK" without distinguishing M365 Agents SDK channel plumbing, the preview Copilot harness in Foundry, and GitHub Copilot.
- Promising enforceable dollar budgets and exact per-agent cost today; cost controls are preview and Fleet cost is an estimate dependent on telemetry.

## Follow-ups

- Leadership asks why the platform cannot just use all 11,000 models through the router. What do you show them? — Pointer: catalog denominator (marketing 11k incl. HF/managed-compute long tail vs Learn 1,900+), router curated pool of tens, tool-compatibility matrix, selection by eval/cost/residency.
- A regulator requires tool-call guardrails before launch, and they are preview. Options? — Pointer: gateway-level deterministic allow/deny plus human approval as the enforceable control, preview guardrails as defence-in-depth, written risk acceptance or launch-scope reduction; never relabel preview as GA.
- Copilot Studio agents are appearing faster than Foundry agents. Does the platform design still hold? — Pointer: yes if Agent 365 is the enterprise registry and identity/data planes are shared; Foundry governance alone would miss them, which is why the two control planes were separated.
- Finance wants a hard monthly cap per agent with automatic blocking. What is real today? — Pointer: cost visibility and quotas now, budget alert/block preview, Fleet cost estimated from telemetry; pair preview budgets with quota and gateway rate limits as enforceable backstops.
- The support agent needs SharePoint knowledge that is only available as a preview remote source. Ship or wait? — Pointer: indexed SharePoint path vs preview remote source status, ACL freshness and residency checks, fallback to indexed subset with coverage measured, flag the dependency.
- How do you prove the platform is governed, not just diagrammed? — Pointer: inventory coverage ratio, guardrail coverage ratio, audit-vs-deny posture per policy, trace completeness into App Insights, eval and red-team cadence with human promotion records.

## Rubric (/100)

- Plane assignment: Foundry build/run vs Copilot Studio/M365 surface vs Entra identity vs Purview/Defender vs Agent 365 enterprise fleet, each with owner and licence: 25
- GA/preview discipline: GA core committed, preview shell fenced with flag, fallback and no-SLA note; status checked per agent type and source: 20
- Claim correction: 11k denominator and router pool, guardrail scope, Insights/eval/Optimizer loop, audit-vs-deny ladder: 20
- Identity, data and distribution order: Entra Agent ID least privilege, classified knowledge, publish gated on readiness incl. private-network caveat: 15
- Observability and FinOps honesty: OTel/App Insights prerequisites, sampling, red-team limits, estimated cost and preview budgets: 10
- Refusals and alternates: what you will not build or promise, with the owning plane or blocking status named: 10

## Closing

Microsoft Foundry is a real platform with a GA core worth building on — and a preview shell that vendor decks quietly promote to finished. The enterprise design is the composition across planes, each with its owner and status: Foundry to build and run, M365 to distribute, Entra to identify, Purview and Defender to protect within their licensed scope, Foundry governance for the developer fleet and Agent 365 for the enterprise fleet. Commit to the GA core, fence the preview, measure coverage instead of asserting it, and the platform survives contact with both auditors and the roadmap.

## Sources

- Curated-topic provenance: Anurag Karuparti, Microsoft Foundry enterprise agents, https://lnkd.in/p/dRkzEWHq — platform-first themes only; newsletter subscriber claim unverified, no post text or diagrams reused.
- Primary: Microsoft Foundry governance overview (formerly Foundry Control Plane). https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview
- Primary: Manage agents / Fleet inventory. https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-agents
- Primary: Guardrails overview (agent guardrails preview, intervention points). https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
- Primary: Hosted agents concept (GA, sandbox, identity, VNet). https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents
- Primary: What is Foundry IQ. https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq
- Primary: Model router models (curated pool). https://learn.microsoft.com/azure/foundry/openai/concepts/model-router-models
- Primary: Agent identity / Entra Agent ID. https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-identity
- Primary: Publish to M365 Copilot / Teams. https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot
- Primary: Agent Optimizer overview (preview, human promotion). https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-optimizer-overview
- Primary: Agent Insights. https://learn.microsoft.com/azure/foundry/observability/how-to/agent-insights
- Nearest existing: [Design the control tower governing a fleet of agents](0249-design-the-control-tower-governing-a-fleet-of-agents-you-cannot-watch-one-by-one.html), [Standardised on AWS: which services, in what composition](0334-standardised-on-aws-customer-support-agent-employee-analytics-copilot-custom-fraud-model.html)
