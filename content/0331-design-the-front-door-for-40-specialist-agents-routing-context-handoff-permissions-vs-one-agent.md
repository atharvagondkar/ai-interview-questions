---
title: 'Design the front door for 40 specialist agents: routing, context handoff and permissions — and when would you replace it with one agent loading skills dynamically?'
group: AI Engineering
order: 331
---
# Design the front door for 40 specialist agents: routing, context handoff and permissions — and when would you replace it with one agent loading skills dynamically?

> Category: Agents / orchestration engineering · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC) whose four patterns were image-only — patterns 1–2 are not reconstructed here. Vercel's V is an internal front door, not a product; Sierra's Pinecone is Sierra's internal agent, not Pinecone the vector-database company; Slack's 10x agents line is a vendor claim. Numbers in the worked example are a labelled hypothetical.

## Prompt

Your company runs 40 specialist agents (data, docs, sales, support, finance, HR, …) and employees cannot guess which one to ask. Design the single front door: how requests are routed, what context crosses the handoff, how permissions are enforced, and how you evaluate routing quality. Then argue the other side: under what conditions would you delete the front door and replace the fleet with one agent that loads skills and tools dynamically — and what would you have to build to make that safe?

## Angle

Routing is a measurable classification problem with a confusion matrix; skill selection inside one loop is a selection problem you must eval in-context. The strong answer designs the router as a cascade with abstain/clarify, treats capability descriptions as versioned code, packages handoffs as typed envelopes with scoped permission tokens and audience checks, and evaluates per-route success — then states the collapse conditions (one trust domain, cross-department dominance, trigger-eval coverage, output audience checks) as engineering prerequisites, not preferences.

## Model solution — key points

- **Router cascade.** Deterministic rules first (explicit commands, channel bindings, entity types), then classifier/embedding match over capability descriptions, then an LLM router for the ambiguous residue only. Capability descriptions are the routing surface: versioned, reviewed, with negative examples ("not for refunds"). Overlapping descriptions between duplicates are the top misroute cause — fix the estate, not just the model.
- **Abstain/clarify/fallback.** Confidence thresholds: above, route; middle, ask one clarifying question offering top candidates; below, generalist or human queue. Log the full candidate distribution for threshold tuning. Budget clarify rate as a cost that buys down misroutes; an always-pick router manufactures confident wrong answers.
- **Context packaging.** Typed, schema-versioned handoff envelope: verbatim request, structured summary, resolved entities, needed prior tool results, scoped permissions token (who asks, channel, audience). Exclude raw credentials, unrelated history and other tenants' data. Specialists reject malformed envelopes loudly. Cross-department requests get a synthesis step merging specialist answers with per-claim provenance.
- **Permissions at dispatch and at delivery.** Per-specialist least-privilege tools/data; router checks requester identity and answer audience before dispatch, so no specialist shows someone what they could not look up directly; re-check audience at delivery (right specialist, wrong channel is still a leak). Audit log per route: requester, candidates, chosen specialist, envelope hash, tools called.
- **Routing evals.** Labelled set from real redacted requests incl. cross-department and unanswerable cases. Per-specialist precision/recall, top confusion pairs, clarify rate, task success conditioned on route (correct route + specialist failure is a different bug). Regression-test on every capability-description change; descriptions are prompts and prompt changes are releases. Router outage behaviour: fail to a directory listing or direct-to-specialist bypass, never silent drop.
- **The one-agent alternative, engineered.** One loop, progressive disclosure: skill descriptions always visible, instructions loaded on trigger, files on demand; dynamic tool subsetting per turn; allowed-tools enforced per loaded skill; context budget accounting (system + loaded skills + tools + history). Its evals: skill-trigger precision/recall per skill, tool-selection error rate, context-rot checks on long threads. Its hard part is permissions: role capability, fine-grained resource scoping and output audience checks inside one loop — the layering Sierra describes for its internal agent Pinecone (not the vector database), where permissions were the hardest problem across 100+ integrations.
- **When to replace the front door.** Collapse when: one trust domain (no permission walls between the domains being merged), tasks are predominantly cross-department so handoff loss dominates, catalogue is small enough that selection accuracy holds, trigger-eval coverage exists per skill, and one team can own the monolith's release cadence. Keep the front door when permission walls, independent team releases or per-domain eval attribution matter. Hybrid is legitimate: front door globally, collapsed one-agent clusters inside domains without internal walls.
- **Compare on one metric.** Same eval set through both: resolved-task rate, error shape (misroutes vs selection errors), model calls/cost per resolved task, permission near-misses. Architecture preference without a shared eval is opinion.

$$ \text{misroute rate} = \frac{\text{routes to a specialist that cannot complete the task}}{\text{routed requests}} \qquad \text{trigger precision} = \frac{\text{correct skill triggers}}{\text{all triggers}} \qquad \text{trigger recall} = \frac{\text{correct triggers}}{\text{should-have-fired}} $$

## Diagram

```text
Request -> router cascade: rules -> classifier -> LLM residue
Below threshold -> clarify with candidates | generalist fallback
Handoff envelope -> specialist with least-privilege tools
Audience check at dispatch and delivery, audit per route
Collapse instead when: one trust domain + trigger evals + audience checks
```

## Worked example

Hypothetical: same 30-task eval (10 single-department, 10 cross-department, 5 permission-sensitive, 5 unanswerable) through both designs. Front door: 26/30 resolved, 2 misroutes concentrated in one overlapping docs pair, 3 clarifications, 1.8 median model calls — fix is rewriting two capability descriptions with negative examples. One agent: 25/30 resolved, 0 misroutes by construction, 3 selection errors (wrong skill twice, one never-trigger), 2.6 median calls, 1 permission near-miss caught only by the output audience check. Decision: keep the front door while HR/finance walls exist; collapse the docs cluster into one skill-loaded agent where no wall exists; re-run the 30 tasks on every description or skill change.

## Alternates

- **Agents-as-tools behind one orchestrator:** specialists exposed as callable tools rather than handoff targets — keeps one conversation owner; watch context growth and attribution.
- **Directory + deep links, no router:** if guess burden is low, a registry with capability search may be enough; routing infrastructure must earn its keep.
- **Per-department front doors:** federated doors where trust domains already partition the company; one global door is not mandatory.

## Traps

- Always-pick routing with no clarify path; ambiguity becomes fluent wrong answers.
- Free-text handoff summaries that drop entities, permissions or provenance.
- Permission check only at dispatch, forgetting the delivery audience.
- Upgrading the router model while duplicate specialists claim identical capabilities.
- Collapsing to one agent without trigger evals or output audience checks, then discovering selection errors and leaks in production.
- Confusing Sierra's internal agent Pinecone with Pinecone the vector database, or treating Vercel's internal V as a purchasable product.
- Comparing routing accuracy for one design against task success for the other.

## Follow-ups

- Two specialists keep stealing each other's requests. Walk your debugging: descriptions, thresholds, or estate overlap — in what order?
- A request needs data + finance + HR. Design the synthesis step and its permission checks.
- Skill catalogue grows from 20 to 200. What breaks first in the one-agent design, and what metric warns you?
- The router is down for an hour. What do users see, and what must never happen?

## Rubric (/100)

- Router cascade with abstain/clarify and candidate logging (20)
- Typed context packaging with scoped permissions (15)
- Permission/audience checks at dispatch and delivery, audit (15)
- Routing evals: confusion matrix, per-route success, regression on description change (20)
- One-agent design: dynamic subsets, trigger evals, context budget (15)
- Collapse conditions and shared-eval comparison (15)

## Closing

Build the door as a measured classifier with typed handoffs and audience-aware permissions; delete it only where one trust domain, trigger-eval coverage and output checks make selection errors cheaper than misroutes.

## Sources

- Seed trigger: Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC — patterns image-only; patterns 1–2 not reconstructed.
- Vercel: https://vercel.com/blog/introducing-eve — internal V front door routing to 100+ internal specialists; eve is the open-source framework.
- Slack (vendor claim): https://slack.com/blog/ai/the-last-mile — 10x agents vendor claim, front-door/identity-aware framing, V case study.
- Sierra: https://sierra.ai/blog/evolving-pinecone-the-ai-agent-sierra-runs-on and https://sierra.ai/blog/ai-pilling-our-company-lessons-learned — internal agent Pinecone (not the vector database), one general agent, three-layer permissions.
- Cross-site companions: engineering implementation, https://atharvagondkar.github.io/ai-engineering-syllabus/0556-front-door-routing-vs-single-agent-skill-loading-in-code-intent-router-evals-context-packaging.html ; product decision, https://atharvagondkar.github.io/ai-pm-syllabus/0525-agent-sprawl-as-a-product-decision-front-door-orchestrator-vs-one-agent-with-loaded-skills.html ; paired question, https://atharvagondkar.github.io/ai-interview-questions/0330-your-company-has-40-departmental-agents-and-employees-dont-know-which-to-ask-front-door-or-one-agent.html
- Local cross-links: [A2A multi-agent orchestration](0056-a2a-multi-agent-orchestration.html) · [Agent Cards routing](0227-agent-cards-engineered-to-win-selection-design-routing-that-does-not-trust-card-prose.html) · [Enterprise AI gateway](0230-design-an-enterprise-ai-gateway-for-10k-internal-apps.html) · [Where does this capability belong?](0246-where-does-this-capability-belong-memory-skill-protocol-harness-rule-or-governed-tool.html)
