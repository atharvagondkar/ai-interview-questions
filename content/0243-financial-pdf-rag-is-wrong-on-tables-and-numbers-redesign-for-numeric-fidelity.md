---
title: 'Financial PDF RAG is wrong on tables and numbers: redesign for numeric fidelity'
group: AI Engineering
order: 243
---
# Financial PDF RAG is wrong on tables and numbers: redesign for numeric fidelity

> Category: Fintech RAG / numeric fidelity · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

RAG over financial PDFs answers text questions well but gets table numbers wrong — wrong quarter, sign, unit. Redesign ingestion, retrieval and answering so numbers stay bound to row/column/period/currency.

## Angle

Cell-level provenance: row/column/unit/period/sign/restatement. Strong answers specify state, idempotency, negative tests and observability, and prove the mechanism against denied, duplicated and adversarial cases — not only the happy path. Structure the answer as: clarify constraints and success criteria, state the design, walk the failure paths, then close with measurement and the decision rule. Interviewers are scoring judgement under ambiguity — what you verify, what you refuse to assume, and how you would know you were wrong.

## Model solution — key points

- Ingestion: layout-aware parsing, table extraction to structured cells with row/column headers, unit/currency/period/sign, footnotes, OCR confidence for scans; keep page/region provenance.
- Chunking: table-aware chunks carrying header context, never split number from its row/column labels; text and table indexes linked by document/section IDs.
- Retrieval: hybrid dense+BM25 (exact terms/numbers), metadata filters company/year/quarter/report type, reranking; wrong-quarter near-duplicates are adversarial slice.
- Answering: numbers quoted from structured cells, deterministic numeric validation/calculator for derived figures, cited-or-refuse when cell confidence low or sources conflict/restated.
- Eval slices: right document wrong quarter, sign flip, unit scale (lakh/crore/million), footnote-qualified figures, scanned-table OCR errors; exact-match numeric accuracy separate from faithfulness.
- Human workflow: low-confidence numeric answers routed to review, analyst correction feedback into extraction rules/golden set.
- Security: document ACL pre-filter, PII/financial data handling, audit of sources used per answer.

## Diagram

```text
Clarify constraints + success criteria
        |
        v
Design: Fintech RAG / numeric fidelity
        |
        v
Gates: permission / budget / quality checks
        |
        +-- fail --> stop, escalate, roll back (fail closed)
        +-- pass --> execute, verify against system of record, audit
```

## Worked example

Worked example: 'Q3 revenue?' retrieves Q2 table chunk with similar text. Metadata filter quarter=Q3 + table cell provenance (Revenue, Q3 FY26, ₹ crore, consolidated) returns 1,248; validator checks growth calc from Q3/Q2 cells deterministically. If OCR confidence on scanned cell 0.62, answer refuses exact figure and shows cropped source region for analyst confirmation instead of guessing.

The quantitative spine to state out loud is:

$$\text{numeric fidelity}=\frac{\text{answers with exact value, sign, unit, period and cell citation}}{\text{numeric questions asked}}$$

In finance a fluent answer with the wrong quarter, sign or unit is a wrong answer with good grammar; fidelity is exact-match against the source cell, or a refusal. Put numbers on your own version of this example in the interview — volumes, rates, latencies, costs — and label every assumption as hypothetical; an answer with explicit arithmetic beats an answer with adjectives.

## Alternates

- {'title': 'Vision model reads page image', 'when': 'Complex layouts/charts; still need cell provenance/validation for audit.'}
- {'title': 'Structured data warehouse only', 'when': 'When filings already parsed upstream; RAG only for narrative/footnotes.'}

## Traps

- Chunking tables into orphan numbers.
- Semantic similarity retrieving wrong quarter.
- LLM arithmetic on extracted numbers without validation.
- Faithfulness score hiding numeric exact-match failure.

## Follow-ups

**1. What is the single metric you would report weekly for this, and what guardrail triggers rollback?**
Anchor on cell-level provenance: row/column/unit/period/sign/restatement. Metric must reflect outcome/success, guardrail quality/safety/cost — pre-committed threshold, not vibes. Start from: Ingestion: layout-aware parsing, table extraction to structured cells with row/column headers, unit/currency/period/sign, footnotes, OCR confidence for scans; keep page/region provenance.

**2. Where does this break first at 10x scale, volume or cost pressure?**
Re-run the arithmetic/bottleneck from: Chunking: table-aware chunks carrying header context, never split number from its row/column labels; text and table indexes linked by document/section IDs. Name binding constraint and first mitigation funded.

**3. How do you evaluate quality before launch — what does the golden set / acceptance test look like?**
Stratified real cases incl. edge/adversarial/permission-negative slices, human-labelled rubric, per-slice ship bars, regression in CI. Human workflow: low-confidence numeric answers routed to review, analyst correction feedback into extraction rules/golden set.

**4. Worst realistic failure: who is harmed, how is it detected and contained?**
Build on: Retrieval: hybrid dense+BM25 (exact terms/numbers), metadata filters company/year/quarter/report type, reranking; wrong-quarter near-duplicates are adversarial slice. Detection signal, blast-radius limit, human escalation, user-visible recovery, audit evidence.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to wedge proving core hypothesis; name falsifying evidence, decision date and owner. Answering: numbers quoted from structured cells, deterministic numeric validation/calculator for derived figures, cited-or-refuse when cell confidence low or sources conflict/restated.

**6. A senior stakeholder demands the opposite approach. How do you handle it?**
Anchor on evidence around cell-level provenance: row/column/unit/period/sign/restatement: time-boxed experiment/pilot with agreed success criteria and named approver, instead of opinion argument.

## Closing

Bind every number to its cell context, filter by period metadata, validate arithmetic deterministically, and refuse when provenance confidence is low.

## Source & status

- Status: practice-style — practice-style, derived from the source post; not claimed as asked at any company.
- Source: Ketan Sagare fintech seed list; Kuldeep Kumar financial-PDF dialogue (practice-style/single-report) — https://www.linkedin.com/posts/kuldeepkumar1207_rag-llm-ai-activity-7461988951604568064-e-gT
