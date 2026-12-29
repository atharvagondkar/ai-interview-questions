---
title: 'Execution accuracy is 85%: make the analytics agent handle follow-ups, ambiguity, stale data and why-questions'
group: AI Engineering
order: 267
---
# Execution accuracy is 85%: make the analytics agent handle follow-ups, ambiguity, stale data and why-questions

> Category: AI engineering / analytics agents and evaluation · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; worked numbers are hypothetical and labelled as such.

## Prompt

Build a natural-language analytics agent over a 300-table warehouse. It answers single questions at 85% execution accuracy. Now make it handle follow-up questions, ambiguous metrics, stale data and 'why did revenue drop?' without inventing causes. Describe the agent loop, state management, clarification policy, statistical tooling, safety boundaries and how you evaluate analytical correctness, not just SQL correctness.

## Angle

85% execution accuracy is the floor; state, claim discipline and layered evals are the job

## Model solution — key points

- Ground in a semantic layer, not raw schema: catalogue retrieval over governed metrics, dimensions, synonyms and value profiles; the model emits structured metric queries, deterministic code compiles joins and access predicates, validates read-only with limits, timeouts and dry-run cost. Free-form SQL is a labelled exploratory fallback with allowlists and tighter budgets.
- Explicit conversational state: metric, dimensions, filters, timeframe, population and definition version carried across turns; follow-ups modify state visibly and answers restate inherited scope. State-diff tests catch silent resets — the most common multi-turn failure.
- Clarification by materiality: ask when interpretations change the answer materially (which revenue definition, which population); assume-and-state when they do not, with one-tap correction. Tune clarification and override rates as product metrics.
- Why-questions via decomposition, not narration: establish baseline and seasonality, decompose movement by contribution share, run deterministic statistical tests and anomaly ranges, label observed versus associated, and refuse causal claims without experiment or quasi-experimental evidence. The model narrates tool outputs; it never does mental statistics.
- Stale-data behaviour as a first-class path: per-metric freshness SLAs and completeness checks; answers carry as-of timestamps; stale or partial data triggers warn, degrade to labelled last-good, or refuse by tier. Restatements bump freshness epochs and invalidate caches.
- Safety boundaries: server-resolved tenant and row-level-security scope enforced as predicates, never model-written filters; tenant-safe cache keys; data-borne prompt-injection defences for table values; destructive-query and cost-bomb budgets with graceful partial answers.
- Layered evaluation: query correctness, definition fidelity, insight validity on planted-truth cases (noise, seasonality, confounds, definition changes), chart correctness, causal-language violations, follow-up scope accuracy, stale-data handling, tenant-leakage probes. Slice reporting with intervals; pooled scores hide failing classes.
- Degradation monitoring: schema drift breaking semantic models, definition-version changes, correction and escalation rates, cost per correct answer; golden sets replay on every model, prompt, schema or definition change.

## Diagram

```text
Question + structured state (metric, filters, window, version)
        |
        v
Plan -> catalogue linking -> structured metric query
        |
        v
Compile + access predicates + validate + dry-run cost
        |
        v
Execute bounded -> verify totals -> stats/chart tools
        |
        v
Claim classifier: observed / associated / causal
        |
        v
Evidence bundle + freshness state; layered eval gates
```

## Worked example

Hypothetical worked example (illustrative numbers only). Baseline: 85% execution accuracy on 400 golden questions (hypothetical). Layered eval finds insight validity 68%, causal-language violations 14% of explanations, follow-up scope errors 18%, stale warnings missing half the time. Fixes ship in order: structured state with diff tests, claim classifier with causal templates gated on evidence type, deterministic stats tools, freshness gating, chart-spec validation. Hypothetical re-test: execution accuracy 86%, insight validity 84%, causal violations 3%, scope errors 4%. A sample why-answer now reads: revenue down 8% week on week, 1.5% versus seasonal baseline; one region contributes 62% of the drop coinciding with an order shift; association labelled, causality explicitly not claimed, as-of and definition version cited. The single metric barely moved; the product became trustworthy.

## Alternates

- **Bigger model, same pipeline.** May lift execution accuracy a few points; does nothing for state amnesia, causal overclaiming or stale-data silence. Test, but do not mistake it for the fix.
- **Self-consistency sampling over SQL.** Helps syntactic variance; shared wrong schema links survive every sample. Spend budget on linking verification and structured queries first.
- **Restrict to certified lookups only.** Safest scope cut: no why-questions until explain-rung evals pass. Valid sequencing, stated honestly to stakeholders.

## Traps

- Reporting pooled 85% while follow-ups and stale cases fail at twice the rate.
- Model-estimated p-values, intervals and percentages instead of deterministic tools.
- Causal verbs in summaries of purely observational decompositions.
- Clarifying everything or nothing; both destroy usability or correctness.
- Row-level security as model-written WHERE clauses.
- Golden sets with only answerable single-turn questions and no planted traps.

## Follow-ups

**1. How do you handle 'same but enterprise only'?**
Modify structured state population, restate inherited scope in the answer, log the state diff, reuse verified definition version.

**2. Ambiguous 'revenue' with three definitions?**
Clarify if material, or answer with the certified definition labelled and variants offered; never silently pick by embedding similarity.

**3. Data is six hours stale against a one-hour SLA?**
Warn or degrade by tier with as-of shown; certified answers refuse or require logged override; alerts annotate the stale window.

**4. Why did revenue drop, in one answer?**
Seasonal baseline, contribution decomposition, statistical caveats, association labelled, causal claim refused with what evidence would settle it.

**5. How do you evaluate analytical correctness?**
Planted-truth golden sets grading conclusion validity, chart honesty, causal language, scope preservation and stale handling per slice.

**6. Tenant leakage test design?**
Identical questions under two tenants including cache paths, row-level-security bypass probes, injection via table values, canaries in production.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Semantic grounding and structured queries | 20 |
| State management and clarification policy | 20 |
| Why-question decomposition and causal discipline | 20 |
| Stale-data and safety boundaries | 15 |
| Layered evaluation design | 20 |
| Degradation monitoring | 5 |

## Closing

I would treat 85% execution accuracy as permission to start, not to ship explanations. The agent grounds in governed definitions, carries explicit state across follow-ups, clarifies only when ambiguity is material, decomposes why-questions with deterministic statistics while policing causal language, and treats stale data as a labelled state rather than a silent input. Evaluation layers insight, chart, language, scope and safety slices over query correctness, because users act on conclusions. That combination — not a bigger model — is what makes follow-ups, ambiguity and why-questions safe.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Sajjad M Khan, 2026-12-27, seed post: an AI analytics platform is not LLM + database (governed foundation, semantic layer, validated queries, analytical correctness, access control, monitoring) — https://lnkd.in/p/dGPHwT6d (author claims unverified)
- Nilesh Tiwari, date not verified in snippet, designing an AI analytics assistant: schema + metric retrieval, why basic text-to-SQL fails — https://www.linkedin.com/pulse/designing-ai-analytics-assistant-top-sql-database-nilesh-tiwari-yl7cc (author claims unverified)
- Dr. Peter Scheinsohn, date not verified in snippet, semantic layer + MCP agent queries; counts do not imply causation — https://www.linkedin.com/posts/peter-scheinsohn_analyticsengineering-dataengineering-semanticlayer-activity-7495387784027947008-a0_6 (author claims unverified)
- Sagar Rathkanthiwar, date not verified in snippet, text-to-SQL cliff; model choice matters less than having a semantic layer — https://www.linkedin.com/posts/sagar-rathkanthiwar-b5537110_text-to-sql-cliff-activity-7501281708994899968-0poq (author claims unverified)
- Databricks documentation, Genie Agents, trusted assets and benchmarks (primary source) — https://docs.databricks.com/aws/en/genie-agents/set-up
