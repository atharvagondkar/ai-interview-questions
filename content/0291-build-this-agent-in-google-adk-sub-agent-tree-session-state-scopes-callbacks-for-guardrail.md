---
title: 'Build this agent in Google ADK: sub-agent tree, session state scopes, callbacks for guardrails — then deploy it to Agent Runtime. What breaks at 10k concurrent sessions?'
group: AI Engineering
order: 291
---

# Build this agent in Google ADK: sub-agent tree, session state scopes, callbacks for guardrails — then deploy it to Agent Runtime. What breaks at 10k concurrent sessions?

> Category: Agents / Google ADK · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Design and build a support-resolution agent in Google ADK: a coordinator delegating to billing, technical and escalation sub-agents, tools into CRM/ticketing, human approval before refunds. Cover LlmAgent/sub-agent tree design, session and state scopes (app/user/session/temp), callbacks for guardrails and telemetry, built-in eval, and deployment to Agent Runtime. Then scale it: 10k concurrent sessions — what breaks first, and how do you fix it?

## Angle

state scope discipline and callback seams are the design; scale breaks on state, fan-out and cost before model quality

## Model solution — key points

- Tree design: coordinator owns routing/escalation policy, specialists own narrow tool sets; delegation descriptions are contracts — vague descriptions cause misrouting loops, so cap depth/fan-out and give every node budgets (steps, tokens, wall-clock).

- State scopes: app: for shared config, user: for profile/preferences, session for task state, temp: for within-turn scratch that must never persist; anything customer-specific in app: is a cross-tenant leak waiting to happen.

- Tools: typed function tools with idempotency keys for writes (refund, ticket update), least-privilege service accounts per sub-agent, structured errors the model can recover from instead of stack traces.

- Callbacks as the control plane: before-model (PII scrub, policy), before-tool (approval gate for refunds, scope check), after-tool (audit, redaction), after-model (output validation) — guardrails in code, not in the prompt.

- Eval: ADK eval sets scoring final answer and trajectory (right sub-agent, right tools, no forbidden calls); regression gate in CI on every prompt/tool/model change; sample production traces into the set.

- Deployment: Agent Runtime for managed sessions/tracing/Memory Bank vs own containers when VPC, residency or cost control demands it; version agents and prompts together, canary by tenant cohort.

- At 10k concurrent sessions: session/state store hot partitions and write amplification, sub-agent fan-out multiplying model calls (cost + tail latency), tool backends (CRM rate limits) saturating, and trace volume. Fixes: externalise state with TTL and sharding by user, cache app:/user: reads, bound fan-out, queue/rate-limit tool calls, sample traces, per-tenant cost ceilings.

- Failure semantics: partial tree failure must degrade to a safe partial answer or human handoff with state intact — never a silent retry that double-refunds; checkpoint after each irreversible step.

## Diagram

```text
Coordinator -> billing / technical / escalation specialists
  state scopes + callbacks wrap model/tool calls
  -> Agent Runtime; budgets, sharded state, tool rate limits at 10k sessions
```

## Worked example

Hypothetical worked example: 10k sessions x avg 6 model calls (coordinator + specialist + tool turns) = 60k calls in flight; at 2s/call that is ~30k calls/s sustained demand — you rate-shape by tenant, route simple intents to a small model, and cache billing lookups, cutting coordinator calls ~40% before buying more quota.

## Alternates

- **Single agent + tools, no tree.** Wins when intents overlap heavily and routing errors cost more than context bloat; simpler evals.

- **Workflow graph instead of free delegation.** Wins when the process is regulated/known: deterministic steps, model only at judgement points.

## Traps

- Putting guardrails in the system prompt instead of callbacks/code

- Persisting temp:/scratch or PII into user: state

- Unbounded sub-agent fan-out with no budgets

- Eval on final answers only, ignoring trajectory/tool misuse

- Calling it 'Anthropic's ADK course' — ADK is Google's; the course is Osmani's personal repo

## Follow-ups

**1. Where does conversation memory live, and what do you refuse to store?**

Session state + Memory Bank for curated facts; refuse raw PII/secrets; retention/deletion per tenant policy.

**2. A sub-agent loops delegating back to the coordinator. Detection and fix?**

Step/depth budgets, delegation graph checks in callbacks, trajectory eval case reproducing it, clearer routing descriptions.

**3. Refund approval: model asks, human approves 20 minutes later. State design?**

Suspend/resume with checkpointed state, approval token bound to exact action payload, expiry and re-validation on resume.

**4. Agent Runtime vs your own GKE deployment — decide.**

Managed speed/tracing vs VPC/residency/cost/portability; exit seam: keep prompts/tools/evals framework-neutral.

**5. How do you prove a prompt change didn't regress billing answers?**

Eval set with trajectory scoring, canary cohort, online acceptance/override metrics, rollback trigger.

**6. Cost per resolved ticket doubles overnight. First three checks?**

Fan-out/looping in traces, model routing change, cache hit collapse; then tool retry storms.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Framing & correctness | 25 |

| Depth: primitives/trade-offs | 30 |

| Production/scale & failure modes | 25 |

| Metrics/evals & judgement | 20 |

## Closing

So my ADK design starts from state and control, not the demo: a shallow sub-agent tree with narrow tools, strict state scopes so nothing leaks across users, callbacks as the guardrail and audit seam, and evals that score the trajectory, not just the final answer. Deployment to Agent Runtime buys managed sessions and tracing, but I keep prompts, tools and evals portable. At ten thousand concurrent sessions the model is rarely what breaks first — state-store hot spots, fan-out cost, and downstream tool rate limits break first, so I bound fan-out, shard and cache state, and put per-tenant cost ceilings in from day one.

## Sources

- Practice-style question built from Hossein Hashemi seed post 2026-12-28 and Addy Osmani's Agent Engineer course (personal open-source, Google ADK stack; author now at Anthropic — not an Anthropic course; FDE/business-value is poster framing), verified in sweep dossier. No company attribution. — https://lnkd.in/p/dBBcBPmF

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
