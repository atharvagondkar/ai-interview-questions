---
title: 'Fundamentals over frameworks: implement the agent loop, tool dispatch and stop conditions from scratch — now what would LangGraph/ADK/OpenAI Agents SDK have given you, and when do you refuse the framework?'
group: AI Engineering
order: 292
---

# Fundamentals over frameworks: implement the agent loop, tool dispatch and stop conditions from scratch — now what would LangGraph/ADK/OpenAI Agents SDK have given you, and when do you refuse the framework?

> Category: Agents / fundamentals over frameworks · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Without any agent framework, implement an agent that researches a topic with search/fetch tools and writes a cited brief: the loop, tool dispatch with schema validation, stop conditions, budgets, retries, checkpointing and tracing. Then map each piece onto LangGraph, Google ADK and the OpenAI Agents SDK: what does each give you, what does each hide, and when do you refuse a framework entirely?

## Angle

own the primitives first; a framework is rented loop/state/HITL, priced in lock-in and debuggability

## Model solution — key points

- Loop anatomy: messages -> model -> tool calls -> validate -> execute -> append results -> repeat, with explicit state object you can serialise; the loop is ~100 lines — the engineering is everything around it.

- Tool dispatch: JSON-schema validation before execution, unknown-tool and malformed-args handling fed back as structured errors, timeouts, idempotency for writes, parallel calls only for independent reads.

- Stop conditions: task-complete signal, max steps/tokens/wall-clock/cost budgets, no-progress detection (same tool+args repeated), human interrupt — every exit path returns state, not an exception.

- Checkpointing/tracing: persist state after each step for resume; trace every model/tool call with cost/latency so failures are debuggable without re-running.

- LangGraph gives explicit graph state, checkpointers, interrupts/HITL; hides little but makes you model everything as nodes/edges. ADK gives sub-agent trees, state scopes, callbacks, managed runtime; ties you to Google's deployment gravity. OpenAI Agents SDK gives handoffs, guardrails, tracing with minimal ceremony; ties primitives to OpenAI's model/tool conventions.

- What frameworks hide: retry/backoff policy, context truncation, state serialisation limits, and where your data transits — each must be verified, not assumed.

- Refuse the framework when: the loop is the product differentiator, compliance requires full control of state/data paths, framework churn exceeds team capacity, or the use case is a fixed workflow wearing agent clothes.

- Adopt when: HITL, durable execution, multi-agent coordination or managed deployment would otherwise be rebuilt badly under deadline — then keep prompts/tools/evals portable as the exit seam.

## Diagram

```text
From-scratch loop (dispatch, stop, budgets, checkpoint, trace)
  -> same agent in LangGraph / ADK / OpenAI SDK -> primitive diff
```

## Worked example

Hypothetical worked example: from-scratch loop ships in a day; week two reveals you need resume-after-crash and human approval — that is the honest moment a framework (graph checkpointing + interrupts) earns its lock-in, and you can now evaluate it against primitives you understand.

## Alternates

- **Framework-first, learn primitives later.** Wins under hard deadline with standard needs; risk is debugging below an abstraction you don't understand.

- **Thin own-harness over framework adapters.** Wins for multi-cloud/exit-sensitive platforms; costs an interface to maintain.

## Traps

- Treating the loop as the hard part and skipping budgets/checkpointing

- Letting the framework silently truncate context or retry writes

- Comparing frameworks on demo speed instead of state/HITL/eval control

- No exit seam: prompts/tools/evals trapped in framework formats

- Building an agent where a deterministic workflow was required

## Follow-ups

**1. Model emits invalid tool arguments repeatedly. Handling?**

Validate, return structured error with schema hint, cap repair attempts, then degrade/escalate; log as eval case.

**2. How do you prevent infinite loops cheaply?**

Step/cost budgets + no-progress detection on (tool,args) hashes + wall-clock cap.

**3. Where does context truncation belong?**

In your loop/harness with explicit policy (summarise tool results, pin instructions), never silent framework default.

**4. Migrate ADK -> LangGraph: what moves, what rewrites?**

Prompts/tools/evals move; state model, delegation and callbacks rewrite — price that before adopting.

**5. Framework adds a feature you need but changes state format. Risk call?**

Pin versions, contract tests on state export, dual-run shadow before upgrading.

**6. When is a workflow better than this agent at all?**

Known steps, audit-heavy, low variance: deterministic graph with model at judgement nodes.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Framing & correctness | 25 |

| Depth: primitives/trade-offs | 30 |

| Production/scale & failure modes | 25 |

| Metrics/evals & judgement | 20 |

## Closing

Fundamentals over frameworks means I can write the loop myself: dispatch with validation, stop conditions and budgets, checkpointed state, full tracing. That knowledge prices every framework honestly — LangGraph rents me graph state and interrupts, ADK rents sub-agent trees and a managed runtime, the OpenAI SDK rents handoffs and guardrails — and each hides retry, truncation and state decisions I still own. I refuse a framework when the loop is the differentiator or compliance needs total control; I adopt one when durable execution and human-in-the-loop would otherwise be rebuilt badly, keeping prompts, tools and evals portable either way.

## Sources

- Practice-style question built from Hossein Hashemi seed post 2026-12-28 and Addy Osmani's Agent Engineer course (personal open-source, Google ADK stack; author now at Anthropic — not an Anthropic course; FDE/business-value is poster framing), verified in sweep dossier. No company attribution. — https://lnkd.in/p/dBBcBPmF

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
