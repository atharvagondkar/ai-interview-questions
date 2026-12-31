---
title: 'Your team published agents to Teams with no governance and no private network: diagnose the exposure and migrate without downtime'
group: Latest — Dec 2026 update
order: 338
---

# Your team published agents to Teams with no governance and no private network: diagnose the exposure and migrate without downtime

> Category: AI Engineering / Microsoft Foundry governance migration · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Anurag Karuparti's Microsoft Foundry enterprise-agents post (https://lnkd.in/p/dRkzEWHq), whose platform-first framing is broadly real but compresses a GA core plus a large preview shell into one apparently finished platform; its newsletter subscriber claim is unverified and is not repeated as fact. Product names, GA/preview status and limits below come from Microsoft primary documentation checked 2026-12-31 — re-verify status before relying on it. Scenario numbers are labelled hypotheticals.

## Prompt

Six months ago a delivery team shipped fast: several Foundry agents are live in Microsoft Teams and M365 Copilot, employees love them, and usage is growing. Security has now reviewed the estate and found the gaps: no complete agent inventory, agents running on a shared project identity with broad downstream permissions, no Purview or Defender coverage confirmed, guardrails assumed rather than configured, no evaluation traces in Application Insights, and the Foundry project is on a public network posture because nobody designed the private-network path before publishing. Diagnose the actual exposure — separating what is genuinely exploitable or non-compliant today from what is merely undocumented — and design the migration to a governed, private-network posture without taking the agents away from employees. State the order of operations, what you freeze, what you rotate, what you re-publish, and how you prove each gap is closed.

## Angle

The scored core is sequencing under live usage: inventory before policy, identity before network, evidence before claims. The failure was not choosing Foundry — publish to Teams/M365 is GA and legitimate — it was treating distribution as the finish line while identity, data, network and observability planes were never built. Candidates who propose "turn on private networking and re-publish" fail on mechanics: network injection is a day-one account decision, portal publish is unsupported for private-network projects, legacy shared identity has no in-place upgrade, and Azure Policy Deny does not remediate existing violations. The migration is a controlled re-platforming behind a stable employee surface, not a settings toggle.

## Definitions first

- **What publishing actually did.** Publish to M365 Copilot / Teams (GA since Jun 2026) compiles a Teams app package and submits it to the Copilot/Teams catalogs; shared scope is immediate, org-wide scope needs M365 admin approval. M365 requires a public-routable endpoint for the agent's Activity Protocol route. For private-network projects, portal publish is unsupported: the supported path is REST publishing with `enable_m365_public_endpoint`, which exposes a scoped public endpoint for that route while the rest of the project stays private. "Fully private and in Teams" therefore means private data plane plus one deliberately scoped public route — anyone promising zero public surface has not read the docs.
- **Shared project identity vs Entra Agent ID.** Legacy agents run under a shared project identity: one principal, accumulated permissions, no per-agent attribution or revocation. Entra Agent ID gives each agent a specialised service principal under a blueprint, starting with no resource permissions, with RBAC granted per downstream resource. There is no in-place upgrade from shared to per-agent identity — migration means new agent identities, re-granted least-privilege RBAC, re-pointed tools and knowledge, and revocation of the shared principal's grants at the end, not the start.
- **Inventory reality.** Foundry governance (formerly Foundry Control Plane) Fleet view auto-discovers supported types — Foundry prompt/workflow/hosted agents, Azure SRE Agent, Logic Apps agents, manually registered custom agents — and does not support classic agents or Azure OpenAI assistants. Copilot Studio agents and third-party agents belong in the enterprise registry (Agent 365), not assumed into Fleet. Until discovery plus manual registration plus M365 catalog reconciliation agree, "we have N agents" is a guess, and every downstream control inherits that error.
- **Audit, deny, block — three different verbs.** Azure Policy guardrail definitions include many still marked preview (tool allow/deny, agent kinds, egress governance); Audit reports non-compliance, Deny blocks new non-compliant create/update, and existing violations persist until remediated. Agent content-safety guardrails are preview and scoped to Foundry Agent Service agents; tool-call and tool-response intervention points are preview. Purview audit visibility is not DLP enforcement, and Defender real-time protection for Foundry agents is preview, audit-mode by default until a block rule is enabled. A control that only observes must never be reported as a control that prevents.
- **Network posture.** Hosted agents support VNet injection and private endpoints, but network injection is a day-one account decision with subnet sizing consequences; an existing public-posture project generally cannot be retrofitted in place, so the private target is a new project/account landing zone with agents redeployed or re-created there. Hosted-agent egress controls are GA; Azure Policy governance of egress is preview. Private CA trust is preview — plan certificate validation accordingly.
- **Evidence plane.** Insights, trace evaluation and Agent Optimizer all depend on OpenTelemetry GenAI traces landing in a connected Application Insights; with no instrumentation there are no findings, no evals and no defensible quality claim, and Fleet cost/token figures are estimates that require telemetry. Missing data in Fleet means unavailable, not zero and not compliant.

$$ \text{exposure} = \sum_{\text{agents}} (\text{reach} \times \text{identity privilege} \times \text{data sensitivity} \times \text{tool side-effects}) \qquad \text{remediate in exposure order, not discovery order} $$

$$ \text{gap closed} \iff \text{control configured} \;\wedge\; \text{enforcement mode verified} \;\wedge\; \text{evidence in telemetry/audit} \;\wedge\; \text{old path revoked} $$

## Model solution — key points

- **Freeze and inventory first, in parallel.** Freeze new agent publishing and new permission grants (break-glass exception path named) so the estate stops moving. Build the inventory from four sources and reconcile: Foundry governance Fleet discovery, M365 Copilot/Teams catalog listings (what employees can actually invoke), Entra ID service principals and blueprint objects, and Azure Policy compliance scans — plus manual registration for custom/third-party agents into Agent 365 as the enterprise registry. For each agent record owner, surface, identity, tools with side-effects, knowledge sources and their classification, network posture, and telemetry status. The deliverable is an exposure-ranked list using the formula above, not an alphabetical catalogue.
- **Diagnose exposure honestly, per plane.** Identity: shared principal with broad grants means any one agent's prompt injection inherits every other agent's permissions — that is the highest-severity finding, ahead of network posture. Data: knowledge sources indexed without classification or ACL verification, Purview scope unconfirmed against licences and auth config — audit may exist while DLP does not. Tools: side-effecting tools (refunds, record updates, messages sent) reachable without deterministic allow/deny or human approval; preview tool-call guardrails cannot be the only control. Network: public project posture with M365's required public route undifferentiated from everything else being public. Observability: no traces, so incidents, quality regressions and cost are all unattributable; scheduled red teaming has never run, and even when it does it is synthetic, single-turn, English-only — a complement to human testing, not a substitute. Separate "exploitable today", "non-compliant today" and "undocumented but probably fine" — conflating them destroys credibility with both security and the business.
- **Build the target landing zone beside production, not inside it.** New Foundry project/account with VNet injection and private endpoints designed day-one (subnet sizing, egress rules, private DNS), Entra Agent ID blueprint with per-agent identities, Toolbox/MCP gateway with deterministic per-tool allow/deny and human approval for side-effecting actions, Foundry IQ knowledge re-indexed from classified, ACL-checked sources (indexed paths preferred; preview remote sources flagged), Application Insights connected with OTel GenAI instrumentation as a launch gate, Azure Policy in Audit first to measure, then Deny for new creates once the target pattern is proven. Purview and Defender scope confirmed against actual licences; Defender audit-mode findings reviewed before any block rule. Preview controls (agent guardrails, policy definitions, cost budgets) are layered as defence-in-depth over GA/enforceable controls, never as the sole barrier.
- **Migrate agent by agent behind the stable Teams surface.** For each agent in exposure order: recreate it in the target project with its own Entra Agent ID and least-privilege RBAC re-granted per resource (expect to discover permissions nobody can justify — that discovery is the point), re-point tools through the gateway and knowledge to the governed indexes, run the evaluation set against production-representative traces before cutover, then re-publish via the REST path with `enable_m365_public_endpoint` so the private project exposes only the scoped Activity Protocol route, obtaining M365 admin approval for org scope. Cut over by updating the Teams app package/catalog entry so employees keep the same agent name and entry point; keep the old agent warm for rollback until evals, traces and user acceptance pass. No downtime comes from parallel running and catalog-level switching, not from mutating the live agent in place.
- **Rotate, revoke and decommission in that order.** After each cutover: rotate any secrets the shared identity touched, revoke the old agent's grants, then — only when every agent has moved — disable the shared project identity's downstream permissions and delete the public-posture project. Revoking early breaks production; never revoking leaves the original exposure intact behind the new architecture. The same discipline applies to knowledge indexes built from unclassified sources and to tool credentials embedded in the old configuration.
- **Prove closure with evidence, then unfreeze.** Each gap closes against the four-part test above: inventory reconciled across Fleet, catalog, Entra and Agent 365 with zero unexplained agents; per-agent identity with RBAC diff reviewed; policy posture showing Audit findings trending to zero and Deny active for new creates; guardrail coverage measured as in-scope requests over total requests, not asserted; traces flowing with Insights findings triaged and evaluation gates in the release path; network validation showing private data plane plus only the scoped public M365 route; Purview/Defender modes stated as audit or enforce per scenario. Only then lift the publishing freeze — into a paved-road template (landing zone, identity blueprint, gateway, eval gate) so the next team cannot repeat the sequence.
- **Communicate the trade-offs in business terms.** Employees keep their agents; the cost is a freeze on new agents, possible permission reductions that break undocumented workflows (surface these during RBAC re-grant, with owners deciding), and a permanent scoped public endpoint for Teams that security must accept as designed exposure with compensating controls. What you refuse: a big-bang weekend cutover, "just enable private networking" on the existing project, reporting preview/audit controls as enforcement, and deleting the old estate before rollback windows close.

## Diagram

```text
Today: Teams/M365 -> public Foundry project, shared identity, broad RBAC
       no inventory, guardrails assumed, no traces, Purview/Defender unknown
Freeze new publishing + grants -> inventory: Fleet + catalog + Entra + policy
Rank by exposure = reach x privilege x data sensitivity x tool side-effects
Build beside prod: private project (VNet day-one), Entra Agent ID per agent,
  Toolbox/MCP gateway allow/deny + approvals, governed Foundry IQ indexes,
  App Insights OTel gate, Policy Audit -> Deny for new creates
Migrate per agent: recreate -> least-privilege RBAC -> evals -> REST publish
  (enable_m365_public_endpoint, scoped route) -> catalog cutover, rollback warm
Then: rotate secrets -> revoke old grants -> delete shared identity/project
Prove: reconciled inventory, coverage ratios, traces, modes audit vs enforce
```

## Worked example

Hypothetical, labelled. Reconciliation finds 14 agents, not the 9 the team believed: 9 Foundry agents in Teams, 3 Copilot Studio agents, 2 classic agents invisible to Fleet. Exposure ranking puts a refunds agent first — org-wide Teams reach, shared identity holding payment-system write access, side-effecting tool, no approval step. Freeze announced with a two-week inventory sprint. Target landing zone built in parallel over three weeks: private project, per-agent Entra identities, gateway with deterministic tool policy, knowledge re-indexed after classification removed one HR source that should never have been indexed. Migration runs agent by agent over four weeks; the refunds agent cuts over with human approval above a threshold amount and eval pass on 400 production-representative cases (hypothetical), employees see the same Teams entry throughout. RBAC re-grant discovers the shared identity held write access to 11 systems; the migrated agents collectively need 4. Policy moves Audit → Deny for new creates in week six; Defender stays audit-mode with findings reviewed weekly, reported as detection, not prevention. Final state: inventory reconciled 14/14 across Fleet, catalog, Entra and Agent 365; guardrail coverage measured at 0.81 of requests (Copilot Studio and classic agents outside agent-guardrail scope, with compensating controls named); shared identity revoked and public project deleted after rollback windows; publishing unfrozen into the paved-road template. Total elapsed nine weeks, zero employee-facing downtime, two undocumented workflows broken by permission reduction and re-approved explicitly by their owners.

## Alternates

- **Rip-and-replace with a maintenance window:** simpler to reason about and faster on paper, but employee-facing downtime, no rollback once identities and catalog entries move, and every undocumented permission dependency surfaces simultaneously in production. Justifiable only if active exploitation is confirmed, in which case containment (disable the agent, revoke the shared identity) outranks continuity and the answer should say so.
- **Govern in place without re-platforming:** add inventory, policy Audit, Purview/Defender and instrumentation to the existing public project and defer private networking and per-agent identity. Cheaper and sometimes the right interim step, but it cannot fix day-one network injection or the no-in-place-upgrade identity limit — so it must be sold as risk reduction with named residual exposure and a dated migration, not as remediation complete.

## Traps

- Proposing to "enable private networking" on the existing project or portal-publish from a private project; network injection is a day-one decision and private projects publish via REST with a scoped public endpoint.
- Treating Azure Policy Audit as enforcement, or assuming Deny cleans up existing violations; existing non-compliance needs explicit remediation.
- Reporting preview agent guardrails, Defender audit mode or Purview audit visibility as blocking controls; mode and scope must be stated per control.
- Assuming Fleet inventory is the estate; classic agents, Copilot Studio and third-party agents need catalog/Entra/Agent 365 reconciliation.
- Revoking the shared identity first for security theatre and breaking every live agent, or never revoking it and leaving the original exposure behind the new design.
- Migrating the agent but re-granting the same broad permissions to its new identity; per-agent identity with copied privilege is attribution without least privilege.
- Declaring victory on architecture diagrams without telemetry: no OTel traces means no Insights, no evals, no coverage ratios and no proof.

## Follow-ups

- Security demands the refunds agent be switched off today. How do you respond? — Pointer: exposure facts first (reach, privilege, side-effects), interim containment options (approval gate, tool disable, scope reduction to pilot group), business impact, decision owner; active exploitation flips the answer to immediate disable.
- An agent breaks after RBAC re-grant because it secretly depended on another team's data. Process? — Pointer: owner identification from inventory, explicit access request with classification check, temporary scoped grant with expiry if justified, record as undocumented-dependency finding.
- Leadership asks why Teams agents cannot be "100% private". Explain. — Pointer: M365 requires a public-routable Activity Protocol endpoint; private data plane plus scoped public route via `enable_m365_public_endpoint`, compensating controls on that route.
- How do you stop the next team repeating this? — Pointer: paved-road landing zone template, publishing gated on identity/eval/telemetry checks, Policy Deny for non-compliant creates, Agent 365 registration as part of the definition of done.
- Defender is in audit mode and Purview DLP scope is partial. What do you tell the auditor? — Pointer: exact modes and scopes, findings and triage cadence, licence/config gaps with dates, compensating deterministic controls; never upgrade verbs.
- Usage doubles during migration and costs spike. Controls? — Pointer: quotas and gateway rate limits as enforceable controls today, preview budget alerts layered on top, Fleet cost treated as estimate until telemetry is complete.

## Rubric (/100)

- Diagnosis quality: inventory reconciliation across Fleet/catalog/Entra/Agent 365, exposure ranking, exploitable vs non-compliant vs undocumented separation: 25
- Mechanics correctness: day-one network injection, REST publish with scoped public endpoint, no in-place identity upgrade, Audit vs Deny vs block, preview scopes: 25
- Migration sequencing: freeze, parallel landing zone, per-agent cutover behind stable Teams surface, rollback, rotate/revoke/decommission order: 20
- Identity and tool governance: per-agent Entra Agent ID, least-privilege re-grant, deterministic gateway policy and approvals over preview guardrails: 15
- Evidence and closure: OTel/App Insights gate, evals before cutover, coverage ratios, four-part gap-closed test, paved road after unfreeze: 15

## Closing

The team did not fail by publishing to Teams; they failed by publishing before the planes underneath existed. The fix is not a toggle but a sequenced re-platforming: freeze, inventory, rank by exposure, build the private governed target beside production, migrate agent by agent behind the surface employees already use, and only then revoke the shared identity and public posture that created the risk. Every control is reported in its true mode — audit, deny or block, GA or preview — and every gap closes with evidence, not architecture. That is what governed migration without downtime actually looks like.

## Sources

- Curated-topic provenance: Anurag Karuparti, Microsoft Foundry enterprise agents, https://lnkd.in/p/dRkzEWHq — platform-first themes only; newsletter subscriber claim unverified, no post text or diagrams reused.
- Primary: Publish to M365 Copilot / Teams. https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot
- Primary: Publish from a private-network (VNet) project via REST. https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot-virtual-network
- Primary: Hosted agents concept (VNet injection, egress, identity). https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents
- Primary: Agent identity / Entra Agent ID. https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-identity
- Primary: Microsoft Foundry governance overview (formerly Foundry Control Plane). https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview
- Primary: Manage agents / Fleet inventory limits. https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-agents
- Primary: Guardrails overview (preview scope, intervention points). https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
- Primary: Guardrail policy quickstart (Audit vs Deny). https://learn.microsoft.com/en-us/azure/ai-foundry/control-plane/quickstart-create-guardrail-policy?view=foundry
- Primary: Defender real-time protection for AI agents (preview, audit default). https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-real-time-protection
- Nearest existing: [Design the control tower governing a fleet of agents](0249-design-the-control-tower-governing-a-fleet-of-agents-you-cannot-watch-one-by-one.html), [Your team built the customer-facing agent inside the employee BI surface — layer-confusion migration](0335-customer-agent-inside-employee-bi-surface-custom-model-where-catalogue-sufficed-layer-confusion-migration.html)
