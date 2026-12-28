---
title: Six MCP servers, 130 tools, 45K schema tokens: what do you cut?
group: AI Engineering
order: 180
---
# Six MCP servers, 130 tools, 45K schema tokens: what do you cut?

> Category: Agents / MCP · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your agent is connected to six MCP servers exposing 130 tools, and tool schemas alone consume about 45K tokens of every prompt. Answers are getting worse and bills are rising. Diagnose the problem and redesign how the agent discovers and uses tools.

## Angle

Sample scenario from the author's agentic-AI question set post; curated scenario, not a reported company loop. Distinct from designing an MCP server: this is tool-surface budgeting.

## Model solution — key points

- Name the real costs: 45K schema tokens are paid on every call in money and latency, crowd out task context and retrieved evidence, and enlarge the choice set so the model picks wrong or near-duplicate tools more often; tool overload is a quality bug, not just a billing bug.
- Measure before cutting: log which tools are actually called per task type, selection accuracy, and error rates; typically a small subset serves most traffic, and some servers are dead weight for this agent's job.
- Scope tools by task and role: give each agent or workflow stage only the tools its job needs (least privilege), so a research stage cannot see payment or deletion tools at all; this is also a security boundary, not only a token saving.
- Replace static exposure with discovery: retrieve relevant tool schemas on demand via search over tool descriptions, load full schemas only for shortlisted tools, or use a two-step pattern where the model first picks a capability area, then receives that area's tools.
- Consolidate the surface: merge overlapping tools, prefer a few well-designed tools with clear parameters over dozens of narrow variants, and write descriptions that disambiguate when to use each tool and when not to.
- Shrink schemas themselves: trim verbose descriptions, remove redundant optional parameters, share enum definitions, and keep examples only where they measurably improve call correctness.
- Cache what remains: stable tool definitions belong in a cacheable prompt prefix where the provider supports it, ordered consistently, so repeated calls do not pay full price for unchanged schemas.
- Validate the redesign: tool-selection accuracy, task success, tokens and latency per successful task, and a regression set of tasks that need the long-tail tools you removed from the default set, proving discovery still finds them.

## Worked example

Audit shows 18 of 130 tools cover 95% of calls. You split the agent into stages with 8-15 tools each, add on-demand schema retrieval for the long tail, and trim descriptions. Schema tokens per call fall from 45K to roughly 4-6K, wrong-tool selections drop because near-duplicates are no longer co-present, and the long-tail regression set still passes via discovery.

## Alternates — when each wins

- **Static minimal tool set** — Use for a narrow, stable agent: hand-pick the few tools it needs and skip discovery machinery.
- **Discovery-first gateway** — Use for a platform serving many agents/tasks: central tool registry with search, permissions and schema loading on demand.

## Common traps

- Adding a bigger context window and calling the problem solved while cost and confusion remain.
- Cutting tools by gut feel without call-frequency and task-success data.
- Keeping dangerous tools visible to every stage for convenience.
- Writing tool descriptions that overlap, so the model cannot disambiguate.
- Optimising token count while silently breaking rare but critical tasks.

## Follow-ups

- **How does tool overload cause compounding errors in agents?** — Each step has a success probability; more wrong-tool and malformed-call chances per step multiply across a trajectory, so per-step accuracy dominates long-task success.
- **How do you defend this agent if it reads untrusted email or web content and calls tools?** — Treat external content as data, least-privilege tools per stage, approval gates for state-changing calls, output validation, and injection red-teaming.
- **When is a single mega-tool with an action parameter better than many tools?** — When actions share auth, validation and semantics and the model handles the enum reliably; worse when it hides distinct permissions or error modes.
- **How do you version tools without breaking agents?** — Schema versioning, backward-compatible parameter changes, contract tests, and staged rollout with tool-call error monitoring.
- **What metrics prove the redesign worked?** — Tokens and cost per successful task, tool-selection precision, malformed-call rate, latency, and long-tail task success, compared on the same eval set.
- **Should sub-agents each get their own tool sets?** — Yes when tasks decompose cleanly: narrower surfaces per sub-agent improve selection and security, at coordination cost the orchestrator must manage.

## Closing (60–90 seconds)

Tools are context, and context is a budget: expose the smallest sufficient surface per stage, discover the rest on demand, and prove selection accuracy improved, not just that tokens fell.

## Source

Paraphrased from: Akhila G — LinkedIn — [source post](https://www.linkedin.com/posts/akhila-g_agentic-ai-activity-7530453846482034688-hH7u)
