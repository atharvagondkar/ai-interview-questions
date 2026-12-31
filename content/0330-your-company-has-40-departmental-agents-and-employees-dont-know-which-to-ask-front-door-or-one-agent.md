---
title: 'Your company has 40 departmental agents and employees don''t know which one to ask. Front door, one agent, or neither — and how do you prove it worked?'
group: AI Product Manager
order: 330
---
# Your company has 40 departmental agents and employees don't know which one to ask. Front door, one agent, or neither — and how do you prove it worked?

> Category: Agents / platform strategy · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC) whose four patterns were image-only — patterns 1–2 are not reconstructed here. Slack's "10 times as many agents as employees" line is a vendor claim without denominator or methodology; Vercel's V is an internal front door (not a product), and Sierra's Pinecone is Sierra's internal agent, not Pinecone the vector-database company. Adoption/usage figures for both are vendor/employer-reported, unaudited. Numbers in the worked example are a labelled hypothetical.

## Prompt

Your company has 40 departmental agents — data, docs, sales, support, finance, HR and more. Employees complain they never know which agent to ask, guess wrong, and give up. Leadership asks you to fix "agent sprawl". Do you put one orchestrator/front door in front of the 40, collapse everything into a single agent that loads skills on demand, or do neither? Walk through how you would decide, how you would migrate, and how you would prove it worked.

## Angle

Sprawl is not an agent-count problem; it is a guessing-cost problem. The strong answer measures the guessing first (wrong-agent starts, abandonment, time-to-first-success), inventories overlap/orphans/permission walls, and only then picks a pattern — front door when trust boundaries and team ownership must survive, one agent when work is cross-department inside one trust domain, neither when the guessing cost is already low. It names the error each pattern introduces (misroute vs tool-selection confusion), pre-registers success metrics, and sets kill criteria for duplicates so the estate does not regrow.

## Model solution — key points

- **Define the problem in user terms.** Agent sprawl = every team shipped an agent and the user inherited routing: guess which agent, remember its scope, restart on a wrong guess. The metric is guess burden, not agent count. Slack's blog claim — "We've seen Slack customers with 10 times as many agents as employees" — is a vendor claim selling Slack as the front door, with no denominator, definition or methodology; cite it as attributed colour, never as your baseline.
- **Measure before building.** Instrument wrong-agent start rate, reformulation rate, abandonment before first useful answer, and time-to-first-success, sliced by department and task type. If guess burden is low, the right answer may be neither pattern — just a registry/directory and better naming. A platform programme justified by agent count alone is how you spend two quarters fixing a non-problem.
- **Inventory the estate.** Every agent: owner, capability claims, data classes, tools/permissions, usage, eval status. Sort findings into overlap (duplicates claiming the same job — routing ambiguity no router can fix), orphans (no owner, live permissions — retire, do not route), and discovery failure (good specialists nobody finds — the only problem a front door directly solves).
- **Pattern 3 — front-door orchestrator.** One entry point routes to team-owned specialists. Buys: per-specialist least-privilege permissions, independent versioning/evals, ownership stays with teams. Pays: misroute rate, clarify/abstain UX below confidence thresholds, handoff context loss, cross-department synthesis. Exemplar: Vercel's internal V routing Slack requests to 100+ internal specialists (d0 for data, Penny for finance), permissions checked on who asks and where; V is internal, the framework under it (eve) is the open-source part. Slack's reported 250% adoption rise after V moved into Slack is vendor-reported with no baseline.
- **Pattern 4 — one agent with loaded skills.** Collapse to a single general agent; skills/tools/context load on demand. Buys: no route to get wrong, unbroken context, shared learning, cross-department jobs in one thread. Pays: tool-selection confusion as the catalogue grows, context rot, skill sprawl inside the monolith, one permission blast radius with audience-check engineering, single owner/version. Exemplar: Sierra's internal agent Pinecone — not Pinecone the vector database — which replaced role agents because work crosses team lines; employer-reported >95% weekly use, with Sierra itself noting outcome measurement is unsolved.
- **Decision variables, stated explicitly.** Permission/data-class walls that forbid collapse (HR/compensation, client isolation, regulated data) → front door. Mostly cross-department work in one trust domain → one agent. Independent team release cadences and per-specialist eval attribution → front door. Small catalogue, one team → one agent, skip router infrastructure. Heavy overlap → merge duplicates first under either pattern.
- **Migration sequence.** Inventory → registry → front door (reversible, preserves ownership, generates routing data showing true overlap) → collapse only the clusters where boundaries allow. Pre-commit duplicate kill criteria (capability overlap and usage floors) and orphan retirement dates, or the estate regrows behind the new door.
- **Prove it worked.** Pre-register: wrong-agent starts and abandonment down to agreed floors, misroute rate with per-route attribution (front door) or tool-selection/skill-trigger error rates (one agent), cost per resolved task not above baseline, zero permission/audience incidents, and a dated review where clusters that still misroute become merge/collapse candidates. Report resolved tasks, not messages or adoption alone.

$$ \text{guess burden} = \frac{\text{wrong-agent starts} + \text{abandoned before first success}}{\text{sessions}} \qquad \text{cost per resolved task} = \frac{\text{routing} + \text{execution} + \text{clarifications} + \text{retries}}{\text{tasks resolved without human rescue}} $$

## Diagram

```text
40 agents: employees guess, guess wrong, give up
Measure guess burden -> inventory overlap, orphans, permission walls
Front door: router guesses, specialists keep permissions and owners
One agent: skills load on demand, selection errors replace misroutes
Prove it: wrong starts, abandonment, cost per resolved task, incidents
```

## Worked example

Hypothetical: telemetry shows 18% wrong-agent starts, 9% abandonment, 6-minute median time-to-first-success across 40 agents. Inventory finds 6 overlapping pairs, 4 ownerless orphans with live permissions, and 2 agents on regulated HR data. Call: retire orphans now; ship a front door (the HR wall forbids full collapse, teams release independently); clarify below a router confidence threshold instead of guessing silently; merge the three docs agents into one specialist once routing data confirms overlap. Quarter targets, pre-registered: wrong-agent starts <3%, abandonment <4%, misroute rate <5% with per-route attribution, cost per resolved task at or below baseline, zero audience/permission incidents. If misroutes concentrate in one overlapping pair, that pair — not the whole estate — is next quarter's collapse candidate.

## Alternates

- **Directory/registry only:** if guess burden is modest and mostly a naming/discovery issue, a searchable registry with capability descriptions may beat both patterns on cost.
- **Hybrid by domain:** front door globally, one-agent collapse inside domains with no internal permission walls (for example all of docs/support) — often the real endpoint; the patterns compose.
- **Do neither, fix overlap:** if duplicates are the whole story, merging agents and retiring orphans may restore guessability without new infrastructure.

## Traps

- Quoting Slack's 10x, V's adoption rise or Pinecone's weekly-use figure as benchmarks instead of attributed vendor/employer claims.
- Writing "Pinecone" without disambiguating Sierra's internal agent from Pinecone the vector database.
- Treating V as a buyable product rather than Vercel's internal front door over its own fleet.
- Choosing collapse across a permission wall because the demo is cleaner; the first audience leak ends the programme.
- Shipping a front door over unresolved duplicates and blaming the router model for estate ambiguity.
- Measuring adoption/messages instead of resolved tasks, wrong starts and abandonment.
- No kill criteria: duplicates keep launching behind the new door and sprawl returns with a router on top.

## Follow-ups

- Your router misroutes 8% of requests, concentrated in two specialists. Model problem or estate problem — how do you tell, and what do you change first?
- A cross-department question needs data + finance + HR context. Walk the front-door synthesis and the one-agent version; where does permission checking happen in each?
- Leadership wants the agent count halved this quarter. Which metric do you put in front of them instead, and what do you promise?
- When would you reverse a collapse back into specialists? What signal, measured how?

## Rubric (/100)

- Problem framed as guessing cost with measurable metrics, not agent count (20)
- Inventory: overlap, orphans, permission walls distinguished (15)
- Both patterns with error surfaces and ownership/permission trade-offs (25)
- Exemplars used with correct attribution and disambiguation (10)
- Migration sequence with kill criteria (15)
- Pre-registered proof: resolved tasks, misroute/selection errors, incidents (15)

## Closing

One door is the goal; where the guessing happens next — router or single-agent selection — is the decision, and permission walls usually make it for you. Measure the guessing, fix the estate, then pick the pattern whose errors you can instrument.

## Sources

- Seed trigger: Patrick Combe, 2026-12-28, https://lnkd.in/p/dnaCQZHC — patterns image-only; patterns 1–2 not reconstructed.
- Slack (vendor claim): https://slack.com/blog/ai/the-last-mile — "10 times as many agents as employees", front-door framing, V case study.
- Vercel: https://vercel.com/blog/introducing-eve — internal V front door over 100+ internal agents; eve is the open-source framework.
- Sierra: https://sierra.ai/blog/ai-pilling-our-company-lessons-learned and https://sierra.ai/blog/evolving-pinecone-the-ai-agent-sierra-runs-on — internal agent Pinecone (not the vector database), one-agent collapse, permissions hardest.
- Cross-site companions: product decision, https://atharvagondkar.github.io/ai-pm-syllabus/0525-agent-sprawl-as-a-product-decision-front-door-orchestrator-vs-one-agent-with-loaded-skills.html ; engineering implementation, https://atharvagondkar.github.io/ai-engineering-syllabus/0556-front-door-routing-vs-single-agent-skill-loading-in-code-intent-router-evals-context-packaging.html ; paired question, https://atharvagondkar.github.io/ai-interview-questions/0331-design-the-front-door-for-40-specialist-agents-routing-context-handoff-permissions-vs-one-agent.html
- Local cross-links: [Choosing an agent workflow pattern](0137-choosing-an-agent-workflow-pattern-for-a-real-product.html) · [Workflow pattern taxonomy](0169-prompt-chaining-routing-parallelisation-orchestrator-workers-evaluator-optimiser.html) · [Where does this capability belong?](0246-where-does-this-capability-belong-memory-skill-protocol-harness-rule-or-governed-tool.html)
