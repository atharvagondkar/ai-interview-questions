---
title: 'Your team says we use LangChain not LangGraph because we don''t need HITL or checkpointing yet: what''s wrong with that sentence, and what do you actually decide?'
group: AI Engineering
order: 316
---
# Your team says we use LangChain not LangGraph because we don't need HITL or checkpointing yet: what's wrong with that sentence, and what do you actually decide?

> Category: Agent frameworks / architecture · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material; company —. Honesty labels: the seed post that triggered this question ("LangChain vs LangGraph: Choosing the Right AI Framework", published 2026-12-26, https://lnkd.in/p/dHFECXZN) has an author unverified in public fetch, so it is cited as a trigger only with no attribution; its chain-vs-graph framing is the pre-1.0 model and the model solution below corrects it from primary sources. Creator references: Tarun Jangra (author claims unverified) for the current layering; Muhammad Huzaifa Khan (name slug-derived, labelled; author claims unverified) for the plain-Python counterpoint. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

You join a team whose support agent is built with LangChain. In your first architecture review, the tech lead says: "We use LangChain, not LangGraph, because we don't need human-in-the-loop or checkpointing yet. When we need approvals and durable state, we'll migrate to LangGraph." A product manager then asks for exactly that: refunds above a limit need human approval, and approvals can take up to two days. What is wrong with the tech lead's sentence, what do you actually decide, and how do you ship the approval feature without a rewrite you don't need?

## Angle

The sentence encodes the pre-1.0 dichotomy — LangChain = sequential chains/RAG, LangGraph = the stateful/HITL option — which stopped being true when LangChain and LangGraph reached 1.0 on 22 October 2025. Since then LangChain's standard agent, `create_agent` plus middleware, runs on the LangGraph runtime, so checkpointing, streaming, HITL and time travel are already available from LangChain itself. The real decision is abstraction altitude — Deep Agents harness vs LangChain framework vs LangGraph runtime vs neither/plain SDK — chosen by control-flow needs, determinism, cost and exit cost, not by feature access. Strong answers correct the premise politely, ship approvals with HITL middleware and a durable checkpointer, handle interrupt/resume idempotency, and name the trigger that would genuinely force a drop to hand-written `StateGraph`.

## Model solution — key points

- Start by correcting the premise, with the layering. LangGraph is the low-level orchestration runtime: state graph (state/nodes/edges, conditional edges, cycles), durable execution, checkpointing per super-step organised into threads, streaming, interrupts, time travel, fault tolerance. LangChain 1.x is the agent framework on top of that runtime: `create_agent` builds the standard model→tools→model loop as a LangGraph graph, and middleware (`before_agent`, `before_model`, `wrap_model_call`, `wrap_tool_call`, `after_model`, `after_agent`) is the customisation surface. Deep Agents is a third layer, an opinionated harness — core agent plus planning, virtual filesystem context, subagents, skills, memory, summarisation. LangSmith is the separate, framework-agnostic platform for tracing, evals, review and Agent Server deployment. So "we use LangChain, not LangGraph" is a category error in 2026: the team already runs on LangGraph; they just have not turned on its persistence features. The claim sometimes seen in posts that "LangGraph is built on top of LangChain" inverts the runtime relationship.
- Ship the approval feature at the current layer; do not migrate. Add `HumanInTheLoopMiddleware` gating the refund tool (approve / edit / reject / respond per tool call), configure a durable checkpointer (Postgres/Redis-class, not in-memory), and key every case by a stable `thread_id`. When the agent reaches a gated refund, execution interrupts durably: state is checkpointed, the process can deploy or die, and when a human approves two days later you resume the same thread with `Command(resume=...)`. That is the whole feature — middleware plus checkpointer plus an approval UI/queue — with no graph rewrite, no new framework, and the existing tools, prompts and evals untouched. Quantify the avoided cost in the room: a migration would re-platform working behaviour to obtain capabilities already present, and would spend the team's risk budget on plumbing instead of on approval UX, policy limits and audit.
- Handle the semantics that actually bite: interrupt/resume idempotency. Checkpointing is at node boundaries, so a resumed node re-runs from its start. Any side effect performed before the interrupt inside that node — or retried after a crash — executes again unless it is idempotent. So the refund tool gets an idempotency key derived from case/order identity, side effects are placed after approval gates or in their own nodes, and you test the real path: pause at approval, kill the process, resume after approval, assert exactly one refund and one audit record. Also design the human side as a system, not a button: approval queue with SLA and escalation when two days becomes five, edit/reject paths that return control to the agent with the human's correction, expiry policy for stale approvals, and an audit trail tying thread, approver, decision and tool arguments. HITL correctness is durable saver + stable thread identity + idempotent tools + tested resume; missing any one silently converts approvals into a demo.
- Name what would genuinely force a drop to LangGraph-direct, so the decision is falsifiable. Drop down when control flow cannot be expressed in the standard loop plus middleware: mandated deterministic steps interleaved with agentic steps in mandated positions (fixed eligibility check → agent gathers evidence → fixed fraud screen → approval → fixed ledger write), explicit branching/fan-out topology you must audit edge by edge, or custom state/reducer semantics. Even then it is composition, not migration: the existing `create_agent` agent becomes one node inside a hand-written `StateGraph`. Conversely, if the roadmap is open-ended, long-horizon tasks, consider moving up to Deep Agents for planning/filesystem/subagents — priced honestly in tokens, latency and variance. The axis is determinism versus agency and abstraction versus control; "complexity" alone decides nothing, and a linear deterministic pipeline can still deserve the runtime for checkpoint/resume.
- Keep the zeroth option and the legacy map in the answer. Neither/plain SDK wins for a single structured LLM call, ultra-low-latency paths, and some proprietary-at-scale systems; a hand-rolled think-act-check loop with a max-steps brake and a human gate before irreversible actions is also how you learn what `create_agent` hides. And if the codebase or its tutorials contain `LLMChain`, `AgentExecutor` or `langgraph.prebuilt.create_react_agent`, label them pre-1.0: legacy chains moved to `langchain-classic` in 1.0, `create_react_agent` is deprecated in favour of `create_agent`, and LCEL/Runnables (`prompt | model | parser`, in `langchain-core`) have no official deprecation found as of December 2026 but are no longer the headline model. A candidate who says "LCEL is deprecated" or "LangChain means chains" is reciting stale material; a candidate who date-stamps claims and checks primary docs is showing the maintenance habit this stack demands.
- Close with the decision rule you will write into the architecture doc. Start high, drop down only for topology: Deep Agents for capable general agents, `create_agent` + middleware for a bespoke loop with policy, `StateGraph` for custom/deterministic control flow, plain SDK when no loop is needed; LangSmith evaluated separately as the observability/evals/deployment platform. Revisit triggers are explicit: approval topology becomes mandated-step workflow, token/variance budget is breached by harness agency, or exit cost/lock-in evidence changes. That converts a framework argument into an engineering decision with owners, costs and reversal conditions.

$$ \text{decision} = \text{abstraction altitude by control-flow need} \;\neq\; \text{feature access} \qquad \text{HITL correctness} = \text{durable checkpointer} + \text{stable thread\_id} + \text{idempotent tools} + \text{tested resume} $$

## Diagram

```text
Tech lead's sentence (pre-1.0):  LangChain = chains/RAG  |  LangGraph = stateful/HITL
                                 "migrate later for approvals"  -> unnecessary rewrite

Post-1.0 stack (22 Oct 2025):
  Deep Agents harness   create_deep_agent (planning, filesystem, subagents)
  LangChain framework   create_agent + middleware  -- runs ON LangGraph
  LangGraph runtime     StateGraph, checkpointers, interrupts, streaming
  LangSmith platform    tracing, evals, review, deployment (orthogonal)
  Neither               plain SDK / hand-rolled loop

Ship approvals now: HumanInTheLoopMiddleware + durable checkpointer + thread_id
                    interrupt -> (2 days, process may die) -> Command(resume=...)
Drop to StateGraph only for custom topology; compose, don't migrate.
```

## Follow-ups (6)

1. **The approval pauses for two days and the service deploys twice meanwhile. What breaks, and how do you prove it doesn't?** With an in-memory checkpointer, everything: paused state vanishes on restart. With a durable saver and stable `thread_id`, the thread resumes from its last checkpoint regardless of deploys. Proof is a test, not an assertion: pause at the gate, kill/restart the process, resume with approve/edit/reject, assert exactly-once refund, correct audit record, and no duplicate tool execution. Also cover pending-writes recovery if the crash lands mid-super-step.
2. **Where exactly does re-execution happen on resume, and what design rules follow?** Checkpointing is at node boundaries; the interrupted node re-runs from its start. Rules: nodes that interrupt must be safe to re-enter; side effects get idempotency keys (case/order identity), sit after the approval gate or in their own node, and never hide before an interrupt call. The same reasoning covers retries and fault-tolerance replays, not just HITL.
3. **Middleware vs tool vs prompt: where do PII redaction, summarisation and approval gating belong, and why?** Middleware, because hooks around model/tool calls enforce policy regardless of what the model decides; tools are model-chosen capabilities (the model may simply not call the redaction tool), and prompt instructions are advisory. Prebuilt `PIIMiddleware`, `SummarizationMiddleware` and `HumanInTheLoopMiddleware` exist precisely because these are loop-policy concerns. Deep Agents being "core agent plus middleware" shows middleware is also how harnesses are built.
4. **When do you move up to Deep Agents, and what do you measure before and after?** When tasks become open-ended and long-horizon and you need planning, filesystem context and subagent isolation without assembling them. Measure task success, token/cost per completed task, latency, variance across runs, and eval pass rates on a fixed dataset; agency that does not buy success rate is a cost centre. Hypothetical example: if harness overhead doubles cost per case (labelled hypothetical) with flat success, stay at `create_agent`.
5. **A teammate proposes hand-writing the whole agent as a StateGraph "for control", but the graph is just model→tools→model. Your response?** That rebuilds the standard loop by hand: more code, same behaviour, slower iteration — control theatre. Ask which topology cannot be expressed via `create_agent` + middleware; if none, keep the framework layer and spend the effort on tools, evals and policy. If a mandated-step topology emerges, compose: agent as one node inside the graph.
6. **When would you refuse both LangChain and LangGraph?** Single structured call, ultra-low-latency path, learning the loop, or proprietary-at-scale where framework overhead, version churn and exit cost dominate. Plain SDK or a small hand-rolled loop with max-steps brake and human gate; adopt the framework when durable pause/resume, approvals, streaming UX, tracing/evals or team maintenance load actually arrive — with the trigger written down in advance.

## Alternate approaches

- **Migrate to LangGraph-direct now (the tech lead's plan).** Defensible only if the approval topology is already mandated-step workflow; otherwise it re-platforms working behaviour for capabilities already present, delays the product feature, and still requires the same checkpointer/idempotency work. If chosen, scope it as composition (agent as node), not a rewrite, and say what topology forced it.
- **External workflow engine (Temporal/Inngest-class) around a plain loop.** A real alternative the official docs themselves acknowledge as runtime substitutes: durable execution, timers and signals owned by the workflow engine, agent loop as activities. Strong when approvals/timers/retries span many non-agent systems; costs a second operational platform and splits agent state from workflow state. Compare who owns pause/resume, replay semantics and lock-in/exit cost.
- **Hand-rolled loop + own persistence.** Maximum control, no framework lock-in, and the fastest way to understand the primitives; you then own checkpointing, resume, streaming, tracing and every edge case the runtime already solved. Reasonable for a small, stable, latency-critical agent; a liability when approvals, forking/time travel or team scale arrive.
- **Deep Agents immediately.** Buys planning/subagents/filesystem context you may not need for a support/refund agent, at token and variance cost. Justified by open-ended task shape and measured success gain, not by "most advanced" positioning — the seed post's one sound conclusion.

## Traps

- Reciting the chain-vs-graph dichotomy as current fact, or inverting the layering ("LangGraph built on LangChain"); both mark pre-1.0 knowledge.
- Treating HITL as a UI button: no durable checkpointer, no stable `thread_id`, no expiry/escalation, no audit — approvals that vanish on deploy.
- Ignoring resume re-execution: non-idempotent refund/payment/email side effects duplicating after interrupt/resume or retry.
- Migrating frameworks to obtain features already present, or hand-rolling the standard loop in StateGraph for "control" with no custom topology.
- Claiming LCEL is deprecated (unverified) or teaching `LLMChain`/`AgentExecutor`/`create_react_agent` as current; failing to date-stamp fast-moving vendor claims.
- Coupling the LangSmith platform decision to the framework decision; rejecting/adopting one because of the other.
- Citing LinkedIn explainer claims (rewrite statistics, token-cost multipliers, checkpoint-security claims) as evidence; they are author claims, unverified, and this topic is saturated with copied explainers.

## Scoring rubric (/100)

- Corrects the premise with post-1.0 layering (runtime/framework/harness/platform, dates, `create_agent` on LangGraph): 25
- Ships approvals without rewrite (HITL middleware, durable checkpointer, `thread_id`, resume path): 20
- Interrupt/resume semantics and idempotency (node-boundary re-execution, keys, kill-and-resume test): 20
- Decision quality: start-high/drop-down rule, topology trigger, neither/plain-SDK option, exit cost: 15
- Legacy accuracy (`langchain-classic`, deprecated `create_react_agent`, LCEL status stated precisely): 10
- Human-system design (queue, SLA/escalation, edit/reject, expiry, audit) and falsifiable revisit triggers: 10

## Closing

The sentence to retire is "LangChain now, LangGraph when we need state and approvals": since 1.0 the approvals and checkpointing are already in the building, one middleware and one durable checkpointer away. Decide altitude by control flow, prove resume semantics under process death, and keep the plain-SDK exit in view — that is the difference between choosing an architecture and reciting a framework comparison.

## Sources (primary, with dates)

- Runtimes, frameworks, and harnesses — https://docs.langchain.com/oss/python/concepts/products — updated 2026-12-11
- What's new in LangChain v1 (`create_agent`, middleware, built on LangGraph, `langchain-classic`) — https://docs.langchain.com/oss/python/releases/langchain-v1 — updated 2026-11-12
- Checkpointers — https://docs.langchain.com/oss/python/langgraph/checkpointers — crawled Dec 2026
- Human-in-the-loop (LangChain middleware) — https://docs.langchain.com/oss/python/langchain/human-in-the-loop — crawled Dec 2026
- Deep Agents vs LangChain vs LangGraph (blog) — https://www.langchain.com/blog/deep-agents-vs-langchain-vs-langgraph — published 2026-08-06
- LangChain and LangGraph 1.0 launch (forum) — https://forum.langchain.com/t/we-launched-1-0-versions-of-langchain-and-langgraph/1904 — 2025-10-22
- Seed explainer (trigger only; author unverified in public fetch) — https://lnkd.in/p/dHFECXZN — published 2026-12-26
- Creator reference, current layering (author claims unverified) — Tarun Jangra, https://www.linkedin.com/posts/tarunjangra01_langchain-langgraph-aiagents-activity-7532130380133605376-n4w-
- Creator counterpoint, plain-Python agent (name slug-derived, labelled; author claims unverified) — Muhammad Huzaifa Khan, https://www.linkedin.com/posts/themuhammadhuzaifakhan1211_aiagents-agenticai-python-activity-7532812819914928128-H8aX
