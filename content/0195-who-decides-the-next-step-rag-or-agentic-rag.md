---
title: Who decides the next step: RAG or agentic RAG?
group: AI Product Manager
order: 195
---
# Who decides the next step: RAG or agentic RAG?

> Category: Agents / RAG · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A team claims their HR policy assistant is 'agentic RAG' because it uses an LLM over documents. How do you test that claim, and when is the agentic version worth its cost?

## Angle

The test is decision authority: similarity deciding what to fetch is retrieval; the system deciding what to do next is agency.

## Model solution — key points

- Ask who chooses the next action: if a fixed pipeline always retrieves-then-answers, it is RAG regardless of branding.
- Agentic RAG earns its name when the system plans sub-questions, selects sources/tools, checks sufficiency, iterates and verifies before answering.
- Use a concrete task: compare current leave policy against latest regulatory requirements, find gaps, cite both sides — single-shot retrieval cannot reliably do the gap analysis.
- Price the agency: extra latency, token cost, failure modes (loops, wrong tool choice) and evaluation difficulty versus answer-quality gain.
- Bound autonomy: max steps, tool allow-list, read-only by default, human approval for actions, and full trace logging.
- Evaluate end-to-end task success and verification quality, not just retrieval metrics; include adversarial and insufficient-evidence cases.

## Worked example

Illustrative: 'What is the leave policy?' needs plain RAG. 'Where does our policy fall short of the new rules, and what should change?' needs decomposition, multi-source retrieval, comparison and a validator — that is the agentic case.

## Alternates — when each wins

- **Workflow with one decision point** — Deterministic pipeline plus a sufficiency check and one retry — most of the value, little risk.
- **Human-led analysis, AI evidence pack** — For high-stakes policy/legal work, AI gathers and compares; humans decide.

## Common traps

- Calling any LLM-over-documents system an agent.
- Adding multi-agent orchestration where a deterministic workflow is safer and cheaper.
- No step budget, tool permissions or traceability for autonomous loops.
- Evaluating only final-answer vibes instead of task success and verification.

## Follow-ups

- **When is plain RAG the right answer?** — Single-hop factual lookup over a stable corpus with citations — most enterprise search.
- **How do you stop agent loops burning budget?** — Step/token/time caps, progress checks, and fallback to a partial answer with sources.
- **Multi-agent vs single agent with tools?** — Multi-agent only when roles genuinely separate (researcher/validator) and coordination cost is justified by evals.
- **Security: documents contain instructions?** — Treat retrieved text as data, not instructions; tool allow-lists and output validation.
- **How do you demo value to leadership?** — Side-by-side task benchmark: plain RAG vs agentic on gap-analysis cases with cost/latency shown.
- **Memory across sessions: needed?** — Only with clear user benefit, consent and deletion controls; otherwise stateless is safer.

## Closing (60–90 seconds)

I would apply the decision-authority test, reserve agentic RAG for multi-step synthesis like policy gap analysis, and bound it with budgets, permissions, traces and task-level evals.

## Source

Paraphrased from: Reshma Sriraman (LinkedIn post distinguishing RAG from agentic RAG; curated concept, paraphrased as a question) — [source post](https://www.linkedin.com/posts/reshmawithai_rag-is-not-agentic-rag-and-adding-an-ai-activity-7497986023298220032-Z6Vr)
