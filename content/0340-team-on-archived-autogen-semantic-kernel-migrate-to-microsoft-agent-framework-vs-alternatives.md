---
title: 'Your team is still on archived AutoGen (and Semantic Kernel) in production — migrate to Microsoft Agent Framework or an alternative without breaking live agents, and defend the target, sequencing and rollback'
group: Latest — Dec 2026 update
order: 340
---

# Your team is still on archived AutoGen (and Semantic Kernel) in production — migrate to Microsoft Agent Framework or an alternative without breaking live agents, and defend the target, sequencing and rollback

> Category: AI Engineering / legacy agent-framework migration · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Raju K's agent-frameworks post (2026-12-30, https://lnkd.in/p/dwJdigwS), whose landscape list is the trigger; the legacy/migration facts below are this question's, from primary sources. Maintenance status (AutoGen archived Nov 2026, Semantic Kernel maintenance, Microsoft Agent Framework 1.0 GA Apr 2026) checked against primary docs/repos 2026-12-31 — re-verify before relying on dates. Scenario numbers are labelled hypotheticals.

## Prompt

Your team runs production agents built over the last two years on Microsoft's earlier stack: several multi-agent workflows on AutoGen, and a set of enterprise integrations on Semantic Kernel. The agents work, users depend on them, and the original authors have partly moved on. Security has now flagged what the framework landscape already knows: AutoGen's repository was archived in November 2026 with no further security fixes, and Semantic Kernel is in maintenance mode — critical and security fixes only, committed for a limited window — with new development happening in Microsoft Agent Framework, the successor built by the same teams, which reached 1.0 GA in April 2026 with stable APIs and an LTS commitment. Leadership asks three questions. One: how exposed are we today, really? Two: do we migrate to Microsoft Agent Framework, or is this the moment to leave the Microsoft stack for an alternative (LangGraph, a provider SDK, Google ADK, Strands, or no framework)? Three: how do we migrate without breaking live agents — sequencing, dual-running, evaluation parity, and rollback? Answer all three, defend the target choice against at least two alternatives, and state what you freeze, what you wrap, what you rewrite, and what evidence would change your recommendation.

## Angle

The scored core is treating this as a risk-and-sequencing problem, not a framework beauty contest. AutoGen in production after archival is an unpatched-dependency exposure whose severity depends on what the agents can reach (tools, data, network, identity), not on how elegant the code is; Semantic Kernel is a slower clock, not an emergency. Microsoft Agent Framework is the default target because it is the supported successor from the same teams with GA/LTS status and the closest conceptual mapping (orchestrations, graph workflows, checkpointing, MCP/A2A) — but the strong candidate still runs the alternative comparison honestly (stack, cloud commitment, durability/approval needs, debug surface, exit cost) and names the conditions under which leaving wins. Candidates who propose a big-bang rewrite, who recommend extending AutoGen, or who cannot sequence inventory → freeze → wrap → dual-run → cutover → rollback fail. Candidates who separate the security exposure clock from the migration clock, and prove parity with trajectory evals before cutover, pass.

## Definitions first

- **Archived means unpatched.** AutoGen's repo was archived in Nov 2026: no security fixes, no maintenance, explicitly not for production use going forward. Every future CVE in AutoGen or its dependency chain becomes your problem to fork-patch or absorb. The exposure is not "the framework might break" — it is "known-vulnerability remediation has ended while the agents still hold tools, credentials and data access."
- **Maintenance means a clock, not a cliff.** Semantic Kernel receives critical/security fixes only, committed for at least a year past Microsoft Agent Framework GA (to roughly Apr 2027), with new features landing in the successor. That is a planned-migration window: no new builds on it, migration sequenced by risk, but not a same-week emergency. Conflating the two clocks — panicking over Semantic Kernel or shrugging at AutoGen — is the first diagnostic error.
- **The successor relationship.** Microsoft Agent Framework (MIT, .NET + Python core, Go in public preview) was built by the AutoGen and Semantic Kernel teams as the unified successor: sequential/concurrent/handoff/group-chat/Magentic orchestrations, graph workflows, checkpointing, MCP/A2A support, model-agnostic with Azure OpenAI/Foundry-first defaults. It is not a rename of either predecessor and there is no promise of drop-in compatibility; migration is a re-implementation behind stable contracts, eased by conceptual mapping, not an upgrade command. Enterprise platform context (Foundry, identity, governance) is in [standardised on Microsoft](0337-standardised-on-microsoft-compose-enterprise-agent-platform-foundry-ga-preview-agent-365.html) and [Teams governance migration](0338-published-agents-to-teams-no-governance-no-private-network-diagnose-migrate.html).
- **Lock-in, precisely.** Microsoft Agent Framework is model-agnostic (Azure OpenAI/Foundry-first; OpenAI, Anthropic, Ollama and other connectors) — the commitment is Azure identity/deployment/observability, not a model. Compare honestly: Claude Agent SDK is a hard Claude-only lock; OpenAI Agents SDK is OpenAI-first with tracing export by default; Google ADK and AWS Strands are model-agnostic with Google/AWS-first defaults; LangGraph is cloud-neutral graph/state runtime (MIT core, commercial/Elastic-licensed server pieces). "Leave Microsoft to avoid lock-in" must name which lock is actually being escaped and which new one is being bought.
- **What must survive migration.** Prompts, tool contracts (schemas, idempotency, caps), evals/trajectory suites, audit schema, identity grants and user-facing surfaces are the portable assets. Framework-specific orchestration glue, state serialisation and callback wiring are the rewrite surface. A migration plan that cannot list both columns is a rewrite estimate disguised as a migration plan.

$$ \text{exposure} = \sum_{\text{agents}} (\text{reach} \times \text{tool side-effects} \times \text{data sensitivity} \times \text{unpatched time}) $$

$$ \text{migration risk} \approx \text{rewrite surface} \times \text{behavioural parity gap} \times \text{cutover blast radius} \qquad \text{dual-run + evals shrink the middle term} $$

## Model solution — key points

1. **Inventory and exposure triage first.** Enumerate every AutoGen and Semantic Kernel agent: owner, users, tools and side effects, data access, identity/credentials, network posture, model endpoints, traffic, and last-deploy date. Rank AutoGen agents by exposure (reach × side effects × sensitivity), because archival risk concentrates where an unpatched dependency holds consequential tools. Immediate mitigations before any migration: freeze new AutoGen/Semantic Kernel builds; pin and scan dependencies; reduce tool scope and identity grants to least privilege; confirm egress controls and audit logging actually exist; wrap the riskiest agents behind the same deterministic caps/idempotency/audit layer you would want post-migration anyway. Semantic Kernel agents enter the same inventory with a slower clock — no new features, migration by risk order inside the maintenance window.
2. **Defend the default target: Microsoft Agent Framework.** Arguments: supported successor from the same teams; 1.0 GA with stable APIs and LTS commitment, versus the 0.x churn of several alternatives; closest conceptual mapping for both predecessor styles (AutoGen-style multi-agent orchestrations including group-chat/Magentic patterns, Semantic Kernel-style enterprise integration), which minimises behavioural translation; .NET + Python continuity for the existing codebase and hiring pool; model-agnostic with Azure-first defaults matching the estate's identity/deployment; MCP/A2A support for tool/protocol standardisation. State the costs honestly: it is a re-implementation, not an upgrade; Azure-leaning defaults deepen cloud commitment; Go support is preview if that matters; and GA/LTS reduces but does not eliminate version discipline.
3. **Run the alternatives comparison like you mean it.** *LangGraph* (Python/TypeScript, graph/state, checkpointing, human-in-the-loop interrupts): the strongest leave-Microsoft candidate if the workflows are stateful/approval-heavy and the team wants cloud-neutral durability — cost is translating multi-agent orchestration patterns into explicit graphs and re-platforming identity/observability wiring. *Provider SDK* (OpenAI Agents SDK soft lock, Claude Agent SDK hard Claude lock): wins only if the team is genuinely committing to one model family and the workflows are harness-shaped rather than durable-graph-shaped; otherwise you rebuild durability yourself. *Google ADK / AWS Strands:* win if a cloud migration is already decided — model-agnostic, but you are buying Google/AWS identity and deployment commitment to escape Azure's, which is a cloud strategy decision wearing a framework costume. *No framework / direct API:* wins for the smallest, most stable agents where owning the loop beats any dependency — see [fundamentals over frameworks](0292-fundamentals-over-frameworks-implement-the-agent-loop-tool-dispatch-and-stop-conditions-fr.html). The recommendation flips if: the estate is leaving Azure anyway, the team stack is TypeScript-first (Microsoft Agent Framework fails that gate; LangGraph.js/Mastra enter), approval/durability requirements dominate and LangGraph's checkpoint/interrupt model proves materially easier to debug in a prototype, or the AutoGen footprint is small enough that a clean rewrite beats successor mapping. Naming flip conditions is what makes the default a decision rather than inertia.
4. **Sequence: freeze → wrap → prototype → dual-run → cutover → retire.** Freeze new builds on both predecessors immediately; the freeze is the cheapest risk reduction available. Wrap existing agents behind stable contracts (tool schemas, idempotency keys, caps, audit events, eval harness) so behaviour is measurable before it moves. Prototype the riskiest AutoGen workflow and one representative Semantic Kernel integration on the target, including the 3 a.m. drill: reconstruct a trajectory, inspect state at an approval/checkpoint, replay without re-firing side effects. Dual-run in shadow: same inputs, compare trajectories and outcomes against the eval suite, investigate divergences as migration bugs until proven otherwise. Cut over by agent/workflow in exposure order — highest-risk AutoGen first once parity is proven, Semantic Kernel by risk inside its window — never by big-bang date. Retire predecessor code, credentials and dependency pins only after the replacement has survived real traffic and a rollback rehearsal.
5. **Parity is trajectory-level, not answer-level.** Multi-agent systems diverge in path before they diverge in output: tool choice, handoff order, retry behaviour, approval timing. The eval suite must score trajectories (correct tools, exactly-once side effects, audit completeness, cost/latency per completed task) on recorded production cases plus adversarial ones, with acceptance thresholds stated before dual-running starts. A migration that matches final answers while doubling tool calls or dropping an approval gate has failed parity in the way that matters.
6. **Rollback and blast-radius control.** Every cutover keeps the predecessor path runnable until parity evidence accumulates; rollback is re-pointing traffic, not redeploying archaeology. Feature-flag by agent/workflow, cap the blast radius of each step, and rehearse rollback once before the first production cutover. Credentials and identity grants for old and new paths are separate, so revoking the archived stack's access at retirement does not break the successor — and so the exposure window visibly closes.
7. **Close the governance loop.** The root cause was adopting frameworks without a maintenance-status check or exit memo. The fix is procedural: dependency/maintenance review for agent frameworks (archival, maintenance mode, licence carve-outs, telemetry defaults, version churn), an exit memo written at adoption for the new target, and a standing rule that comparison posts recommending archived software (AutoGen, Semantic Kernel for new builds, Swarm, LlamaIndex.TS) are stale by definition. Report exposure burn-down — agents remaining on archived code, weighted by reach — until it reaches zero.

## Diagram

```text
Today: AutoGen agents (ARCHIVED Nov 2026, no security fixes)
       Semantic Kernel agents (maintenance, fixes only, clock to ~Apr 2027)
  |
  v
1. Inventory + exposure triage (reach x side effects x sensitivity)
2. Freeze new builds on both; least-privilege + caps/idempotency/audit wrap
3. Target decision: Microsoft Agent Framework (successor, 1.0 GA, LTS)
   vs LangGraph / provider SDK / ADK / Strands / no framework
   -> flip conditions named (leaving Azure, TS stack, durability proof)
4. Prototype riskiest workflow + 3 a.m. trajectory drill
5. Shadow dual-run, trajectory-level parity thresholds stated in advance
6. Cut over by agent in exposure order; rollback = re-point, rehearsed
7. Retire predecessor code/credentials; exposure burn-down to zero
```

## Worked example

Hypothetical (illustrative only): inventory finds six AutoGen workflows (two with write access to customer systems, four read-only reporting), nine Semantic Kernel integrations, and traffic concentrated in three agents. Exposure order puts the two write-capable AutoGen workflows first; both get least-privilege identity reduction, idempotency keys and audit wrapping in week one, before target selection finishes. The prototype migrates the riskiest workflow to Microsoft Agent Framework and a stateful approval slice to LangGraph in parallel; trajectory parity is comparable, but the team's .NET/Python estate, Azure identity wiring and orchestration mapping make the successor the lower-risk target, with LangGraph documented as the flip option if the Azure commitment changes. Shadow dual-running over recorded production cases catches one behavioural divergence — a handoff-order difference that doubles a tool call — fixed before cutover, which is exactly what dual-running is for. Cutover proceeds agent by agent over six weeks, Semantic Kernel integrations following inside their maintenance window; rollback is rehearsed once and never needed. Exposure burn-down (write-capable agents on archived code) reaches zero in week three, full retirement in week eight. All numbers hypothetical; the sequencing — mitigate, decide with flip conditions, prove trajectory parity, cut over by exposure — is the reusable part.

## Alternates

- **Leave for LangGraph:** defensible and sometimes correct — cloud-neutral, checkpoint/interrupt model purpose-built for durable approval workflows, Python+TypeScript. Price the translation of multi-agent patterns into explicit graphs and the re-platforming of identity/observability; win the argument with a prototype drill, not preference.
- **Leave for a provider SDK:** correct only under genuine single-model commitment (Claude hard lock accepted explicitly, or OpenAI-first with tracing governance handled) and harness-shaped workflows. For durable multi-step approvals you will rebuild checkpointing yourself — name that cost.
- **Leave for ADK/Strands:** correct when the cloud decision precedes the framework decision. Otherwise it trades one cloud commitment for another and adds migration surface for no risk reduction.
- **Rewrite the smallest agents framework-free:** correct where the loop is small and stable; owning the code removes the archival-risk class entirely for those agents. Keep prompts/tools/evals portable either way.
- **Stay and fork-patch AutoGen:** almost never defensible — you adopt maintenance of an archived multi-agent framework to avoid a migration the successor was built to enable. The burden of proof is extreme and time-boxed if ever attempted.

## Traps

- Recommending AutoGen for anything new, or treating archival as a paperwork issue while write-capable agents run unpatched.
- Panicking over Semantic Kernel and neglecting AutoGen — the clocks run at different speeds; sequence by exposure.
- Big-bang rewrite: no inventory, no wrap, no dual-run, cutover by date, rollback by hope.
- Answer-level parity only, missing trajectory divergence (tool choice, handoff order, approval timing, exactly-once).
- "Migrate to the successor" as inertia without alternatives, flip conditions or a prototype drill — or leaving Microsoft to escape a lock-in that was never named.
- Assuming drop-in compatibility: Microsoft Agent Framework is a successor, not an upgrade command; budget re-implementation behind contracts.
- Migrating the framework while leaving identity over-privileged, tools non-idempotent and audit absent — the exposure survives the migration.
- Forgetting the small print on alternatives: Claude hard lock/split licence, OpenAI tracing export, Mastra `ee/` terms, LangGraph server terms, 0.x churn.
- Retiring predecessor credentials/code before parity evidence and a rehearsed rollback exist.
- No procedural fix: the next framework gets adopted from a ranking post with no maintenance check or exit memo, and the cycle repeats.

## Follow-ups

- **"How exposed are we, in one sentence?"** Every AutoGen agent is running on a dependency with no security-fix path; severity is set by what those agents can reach and change, which is why inventory and least-privilege come before target selection.
- **"Why not wait until something breaks?"** Archival risk is vulnerability-driven, not breakage-driven: the first relevant CVE converts waiting into an emergency migration under incident conditions, the most expensive sequencing there is.
- **"Semantic Kernel still gets fixes — can we build on it?"** No new builds: maintenance mode means the feature and ecosystem centre has moved, and every new integration enlarges the eventual migration inside a finite window.
- **"What would make you choose LangGraph instead?"** Leaving Azure, a TypeScript-first stack, or prototype evidence that checkpoint/approval debugging is materially better for our workflow shape — stated in advance, tested in the drill.
- **"How do we know the migrated agent behaves the same?"** Trajectory-level parity on recorded production cases against pre-stated thresholds during shadow dual-running, plus exactly-once and audit-completeness checks — not spot-checked final answers.
- **"What is the rollback if cutover misbehaves?"** Re-point traffic to the still-runnable predecessor path per agent, rehearsed before first cutover, with separate credentials so neither path's revocation breaks the other.

## Rubric (/100)

- Exposure diagnosis (archived vs maintenance clocks, inventory, least-privilege mitigation): 20
- Target defence (Microsoft Agent Framework successor case, GA/LTS, mapping, honest costs): 20
- Alternatives comparison with named flip conditions (LangGraph/provider SDK/ADK/Strands/none): 20
- Sequencing (freeze, wrap, prototype drill, shadow dual-run, exposure-order cutover): 20
- Trajectory parity, rollback rehearsal, credential separation, retirement criteria: 10
- Governance fix (maintenance checks, exit memo, stale-comparison rule) and honesty: 10

## Closing

Archived is not a version number; it is the end of the security-fix path for code that still holds tools and credentials. Mitigate by exposure, migrate to the supported successor unless named flip conditions say otherwise, prove trajectory parity in shadow, and cut over agent by agent with a rehearsed way back. That is how live agents survive their framework's retirement.

## Sources

- Seed trigger: Raju K, 2026-12-30, https://lnkd.in/p/dwJdigwS — landscape framing only; legacy/migration analysis is this question's. Author claims unverified.
- Primary: Microsoft Agent Framework (AutoGen/Semantic Kernel successor) https://github.com/microsoft/agent-framework · Go preview https://github.com/microsoft/agent-framework-go
- Primary: OpenAI Agents SDK https://developers.openai.com/api/docs/guides/agents/quickstart · Claude Agent SDK https://github.com/anthropics/claude-agent-sdk-python · Google ADK https://github.com/google/adk-python · AWS Strands https://github.com/strands-agents/harness-sdk
- Primary: LangChain overview (LangGraph relationship) https://docs.langchain.com/oss/python/langchain/overview · Mastra https://github.com/mastra-ai/mastra · Vercel AI SDK https://github.com/vercel/ai
- Cross-links in this site: [standardised on Microsoft](0337-standardised-on-microsoft-compose-enterprise-agent-platform-foundry-ga-preview-agent-365.html), [Teams governance migration](0338-published-agents-to-teams-no-governance-no-private-network-diagnose-migrate.html), [fundamentals over frameworks](0292-fundamentals-over-frameworks-implement-the-agent-loop-tool-dispatch-and-stop-conditions-fr.html), [framework re-decision under pressure](0339-team-picked-crewai-from-a-ranking-typescript-stateful-approval-workflow-re-decide-framework-by-stack.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-engineering-syllabus/ · https://atharvagondkar.github.io/ai-pm-syllabus/ · https://atharvagondkar.github.io/system-design-syllabus/
