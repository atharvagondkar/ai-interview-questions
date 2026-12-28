---
title: RAG answers questions; agentic RAG pursues a goal — design the difference
group: AI Engineering
order: 173
---
# RAG answers questions; agentic RAG pursues a goal — design the difference

> Category: Agents / RAG · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your team has a working RAG system and wants to call it 'agentic RAG' by adding a chatbot front end. Explain what actually makes retrieval agentic, and design an agentic version for a task such as comparing the current leave policy against the latest regulatory requirements and reporting the gaps.

## Angle

Seed agentic-RAG concept post; curated framework, not a reported company loop. Tests the decision-authority distinction and a verifiable multi-step design.

## Model solution — key points

- Apply the decision test: in plain RAG, similarity decides what is retrieved and the pipeline is fixed; in agentic RAG, the system itself decides what to look for next, which source or tool to use, whether evidence is sufficient, and when to stop.
- Decompose the goal before retrieving: for the leave-policy task, plan sub-questions (current policy clauses, latest requirements, effective dates, jurisdictions), because one similarity search cannot retrieve a comparison that does not exist as a single passage.
- Retrieve iteratively with evidence tracking: each step issues targeted queries, records which source and version supports which claim, and identifies missing pieces that trigger follow-up retrieval instead of generating from partial evidence.
- Use tools beyond vector search where the task demands it: structured sources, document diffing, date/version lookup and calculators via MCP or APIs, chosen by the agent under least-privilege permissions rather than hard-coded for every query.
- Add a verification stage separate from generation: a validator checks each reported gap against cited clauses from both documents, flags unsupported claims, and can send the workflow back for more retrieval; this is where agentic systems earn or lose trust.
- Bound the autonomy: step, time and cost budgets, maximum retrieval rounds, human approval before any external action or report distribution, and a deterministic fallback to plain RAG answers when the agent cannot verify.
- Evaluate trajectories, not just final text: did it consult both sources, use current versions, cover all required clauses, and cite correctly; build golden tasks with known gaps so completeness is measurable.
- Know when not to agentify: single-fact lookups, high-volume simple Q&A and strict-latency paths stay plain RAG, because agent loops add cost, latency and compounding-error surface that must be justified by task complexity.

## Worked example

Leave-policy gap analysis: the planner lists required topics (accrual, carry-over, parental leave, notice periods); retrieval pulls the current internal policy clauses and the latest requirement clauses with versions/dates; a comparison step aligns them topic by topic; the validator re-checks each claimed gap against both citations and rejects two unsupported gaps, triggering one more retrieval round; the final report lists verified gaps with clause-level citations and an explicit 'not covered' section.

## Alternates — when each wins

- **Deterministic workflow with LLM steps** — Use when the comparison structure is fixed and known: scripted retrieval per topic plus LLM comparison is cheaper and more predictable than a free agent.
- **Plain RAG with better retrieval** — Use for factoid Q&A where one good retrieval and grounded answer meets the eval bar.

## Common traps

- Calling any RAG with a chat UI or a single LLM call 'agentic'.
- Letting the agent loop unbounded with no step/cost budget or stop condition.
- Generating the comparison in one pass with no evidence tracking or verification.
- Using stale document versions because retrieval ignored effective dates.
- Agentifying simple lookups and paying agent cost/latency for no gain.

## Follow-ups

- **How is multi-agent RAG different from one agent with tools?** — Specialised agents (retriever, analyst, validator) under an orchestrator can isolate context and checks, but add coordination cost and failure modes; justify by task decomposition, not fashion.
- **How do you stop the agent retrieving forever?** — Budgets on steps/tokens/time, sufficiency criteria per sub-question, diminishing-returns detection, and escalation to a human or partial answer with stated gaps.
- **Where does memory fit in agentic RAG?** — Short-term working memory for the task's evidence and plan; long-term memory only for approved, permissioned facts, with the same access controls as retrieval.
- **How do you measure retrieval quality inside an agent?** — Per-sub-question recall against known relevant clauses, citation precision, and end-task completeness on golden tasks; final-answer scores alone hide lucky guesses.
- **What role does MCP play here?** — Standardised tool/source access with schemas and permissions, so the agent can call document, HRIS or regulatory sources without bespoke integrations per tool.
- **When does agentic RAG become a liability in production?** — Unbounded cost/latency, unverifiable claims in regulated outputs, or permissions the agent can exceed; mitigate with budgets, validation, approvals and audit logs.

## Closing (60–90 seconds)

Agentic is about who decides the next step: if the system plans, retrieves iteratively, verifies against citations and knows when to stop, it is agentic RAG; otherwise it is RAG with new branding.

## Source

Paraphrased from: Reshma Sriraman — LinkedIn — [source post](https://www.linkedin.com/posts/reshmawithai_rag-is-not-agentic-rag-and-adding-an-ai-activity-7497986023298220032-Z6Vr)
