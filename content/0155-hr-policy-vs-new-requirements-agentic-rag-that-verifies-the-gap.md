---
title: HR policy vs new requirements: agentic RAG that verifies the gap
group: Forward Deployed Engineering
order: 155
---
# HR policy vs new requirements: agentic RAG that verifies the gap

> Category: Agents / RAG · Difficulty: very hard · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A customer wants an assistant that compares their current HR leave policy against the latest regulatory requirements and flags the gaps. Plain RAG retrieves similar text; this needs multi-source comparison and verification. Design the agentic system: who decides what happens next, how are gaps verified, and where does a human sign off?

## Angle

The decision-authority test: retrieval by similarity vs an agent that plans, compares and verifies.

## Model solution — key points

- Name why plain RAG fails here: similarity retrieval returns text about leave, but the task is a structured comparison — extract obligations from source A, extract current provisions from source B, diff them clause by clause, and cite both sides. That's a plan, not a lookup.
- Decompose into bounded roles: an orchestrator that plans the comparison, retriever/extractor agents per source (policy docs vs regulation), an aggregator that builds the clause-level diff table, and a validator that checks every claimed gap against quoted source text before it is shown.
- Ground every cell: each row of the gap table carries citations to the exact policy clause and regulatory clause, effective dates and jurisdiction — an uncited gap is treated as a hallucination until proven otherwise.
- Handle the messy realities: multiple policy versions (which is current?), amendments with future effective dates, jurisdiction variants, and obligations stated implicitly across documents. Version/effective-date metadata is a first-class filter, not a prompt hope.
- Decision authority stays explicit: the agent decides retrieval strategy and flags candidate gaps; a human (HR/legal) decides interpretation and action. High-stakes or low-confidence rows route to review with the evidence bundle attached.
- Evaluate on known cases: seed test pairs where gaps are known (including 'no gap' controls), measure gap precision/recall and citation accuracy, and regression-test whenever regulation or policy corpus updates.

## Worked example

Policy grants 12 weeks parental leave; new requirement is 14 weeks plus a notification duty. System extracts both clauses with citations and dates, flags 2 gaps (duration, notification) and correctly reports no gap on pay rate. Validator rejects 1 spurious gap whose 'regulatory' citation actually came from an outdated draft version — caught by effective-date filtering. HR reviewer confirms in minutes because every row shows its evidence.

## Alternates — when each wins

- **Deterministic diff on structured data** — If policies/regs exist as structured rules, a rules engine diff beats agents — use AI for extraction, code for comparison.
- **Checklist copilot** — Lower-stakes version: agent assembles evidence per obligation, human does the comparison — faster to trust, slower to scale.

## Common traps

- Bolting a chat UI onto similarity search and calling it agentic — nobody owns the comparison logic.
- Letting the agent assert gaps without clause-level citations from both sources.
- Ignoring versions/effective dates, so superseded policy or draft regulation drives the diff.
- Automating the legal interpretation instead of flagging for human decision.

## Follow-ups

- **Regulation is ambiguous and lawyers disagree. What does the system output?** — Flag as 'interpretation needed' with both readings cited; never pick a side silently.
- **How do you keep this current as regulations change?** — Monitored ingestion with change detection; re-run diff only for affected clauses; notify owners of new candidate gaps.
- **Multi-agent vs one well-prompted agent — how do you choose?** — Start single-agent with tools; split roles only when context, parallelism or independent validation measurably helps — complexity is a cost at a customer site.
- **Customer wants it to auto-update the policy document. Response?** — Draft redlines for human approval, full audit trail; auto-publishing policy is a governance decision, not a feature toggle.
- **What breaks with scanned PDFs and tables in the policy?** — Layout-aware parsing, table extraction checks, OCR confidence flags; low-confidence extractions routed to human verification.
- **How do you prove ROI to the CHRO?** — Hours per regulatory-change review before/after, gaps caught pre-audit, review cycle time — measured on their calendar, not model benchmarks.

## Closing (60–90 seconds)

Agentic means something decides what happens next. Here the agent plans the comparison, extracts from both sources, and a validator checks every gap against cited clauses — while the human keeps the legal decision. That's the line between RAG and an agent you'd deploy.

## Source

Paraphrased from: Reshma Sriraman (LinkedIn): 'RAG is not Agentic RAG' — HR leave-policy vs latest-requirements gap analysis, orchestrator/agents/aggregator/validator, MCP tool access — [source post](https://www.linkedin.com/posts/reshmawithai_rag-is-not-agentic-rag-and-adding-an-ai-activity-7497986023298220032-Z6Vr)
