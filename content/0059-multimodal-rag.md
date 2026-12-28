---
title: Multimodal RAG
group: AI Engineering
order: 59
---
# Multimodal RAG

> Category: Multimodal / RAG · Difficulty: hard · Company: — · Status: practice-style · Sourcename: Practice-style — authored for this bank, not reported as asked anywhere

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

RAG over PDFs with tables, charts and scanned pages. Ingestion, retrieval and answer grounding design.

## Solution

### Points

- Parsing: layout detection, table extraction to structured form, OCR with confidence, keep page/region provenance.
- Index: text chunks + table summaries + image embeddings; hybrid retrieval; rerank with cross-encoder.
- Answers cite page/region; numbers from tables quoted exactly, chart values flagged as read-off estimates.
- Evals: questions requiring table/chart reading as separate slices; failure taxonomy by document type.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is layout-aware parsing and visual grounding.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
PDFs: text + tables + charts + scans
        |
        v
[Layout detection; table extraction to structured
 form; OCR with confidence; page/region provenance]
        |
        v
Index: text chunks + table summaries + image embeddings
        |
        v
Hybrid retrieval -> cross-encoder rerank
        |
        v
Answer cites page/region; table numbers exact,
chart values flagged as read-off estimates
Eval slices: table/chart questions, by document type
```

## Deep dive — derivations, edge cases and decision rules

Multimodal RAG fails at ingestion more than at retrieval: a table flattened into prose loses row/column structure, a chart reduced to alt-text loses values, and OCR errors silently corrupt numbers that answers then quote with confidence. The design response is to index multiple representations of the same region — extracted text, structured table (markdown/JSON with headers), a generated caption/summary, and a visual embedding of the page or region image — each carrying provenance (document, page, bounding box) so answers can cite and users can verify. Retrieval fuses signals: dense text embeddings, BM25 for exact terms/numbers, and visual embeddings for layout-heavy pages, combined by reciprocal rank fusion with $k \approx 60$:

$$\text{score}(d) = \sum_i 1/(k + \text{rank}_i(d))$$

which is robust because it uses ranks rather than incomparable raw scores. A cross-encoder reranker over the fused top-50 then optimises precision at the top, where the generator actually reads. Chunking must respect layout: split on headings and table boundaries, keep table headers attached to row chunks (a row without headers is meaningless), and overlap sparingly. The grounding rule differs by modality: numbers from extracted tables can be quoted exactly with citation; values read off chart axes are estimates and must be flagged as such, with axis scale noted; scanned-page OCR below a confidence threshold should route to a vision model reading the region image rather than trusting corrupted text. Late-interaction visual retrievers (ColPali-style) embed page images directly and score by MaxSim over patch embeddings, $\sum_i \max_j \text{sim}(q_i, d_j)$, skipping OCR entirely — strong on layout, but storage-heavy since each page keeps hundreds of patch vectors instead of one.

**Hypothetical worked example.** Corpus: 50,000 PDFs averaging 10 pages = 500,000 pages. Text-only index: ~5 chunks/page = 2.5M vectors at 1,536 dims FP16 $\approx 2.5\text{M} \times 3\ \text{KB} = 7.5$ GB — trivial. ColPali-style multi-vector: ~1,000 patch vectors/page at 128 dims $\approx 256$ KB/page, totalling ~128 GB before index overhead — 17× the storage, plus heavier scoring. Sensitivity: if only 15% of pages contain tables/charts/scans that text extraction mangles, a hybrid — text index for all, visual index only for flagged pages — costs $7.5 + 0.15 \times 128 \approx 27$ GB and captures most of the quality gain; the crossover to full visual indexing comes when layout-heavy pages dominate or OCR quality is uniformly poor. Retrieval quality sizing: if recall@10 on table questions is 70% text-only vs 88% hybrid on your eval slice, and table questions are 25% of traffic, overall answerable-question rate rises by $0.25 \times 18 = 4.5$ points — worth it if those questions carry revenue/compliance weight, not if they are rare. Ingestion cost matters too: vision-model captioning of 500k pages at a hypothetical USD 0.01/page is USD 5,000 one-off, cheap against serving, but re-ingestion on every parser upgrade must be budgeted.

**Edge cases and probes.** Merged cells, multi-page tables, and footnotes carrying units ("figures in USD millions") are where table extraction silently lies; keep the region image linked so the generator or a verifier can check the structured extraction against pixels for high-stakes numbers. Charts with dual axes, log scales, or truncated axes mislead both humans and vision models — flag chart-derived numbers as estimates with the axis noted. Scanned pages: OCR confidence per region, language detection, and handwriting each need routing rules. Permissioning: provenance must carry ACLs so retrieval filters by viewer before ranking, never after generation. Freshness: document versions must supersede chunks atomically, or answers cite a mix of v1 and v2 figures. Evaluation slices by modality are non-negotiable — a single average hides that text questions score 92% while chart questions score 55%; build the golden set with explicit table/chart/scan quotas and failure taxonomy by document type. "Just send page images to a vision LLM" works for small corpora but cost and latency scale with pages per query; retrieval still decides which pages deserve that spend.

**Decision rules.** Index text + structured tables + captions for every document; add visual embeddings for pages flagged layout-heavy or low OCR confidence, expanding only if slice evals justify storage. Fuse with RRF and rerank top-50 with a cross-encoder; tune fusion weights on the modality-sliced golden set. Quote table numbers exactly with page/region citations; label chart read-offs as estimates; abstain or escalate when OCR confidence is low and no visual fallback exists. Ship only when each modality slice meets its own recall@10 and answer-accuracy bar — no averaging away a broken chart slice. Re-run ingestion evals on parser changes; a parser upgrade is a data migration, not a library bump.

### Sources

- Faysse et al., ColPali: Efficient Document Retrieval with Vision Language Models: https://arxiv.org/abs/2407.01449
- Khattab and Zaharia, ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT: https://arxiv.org/abs/2004.12832

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

layout-aware parsing and visual grounding

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around layout-aware parsing and visual grounding: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Parsing: layout detection, table extraction to structured form, OCR with confidence, keep page/region provenance. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to layout-aware parsing and visual grounding; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Index: text chunks + table summaries + image embeddings; hybrid retrieval; rerank with cross-encoder. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on layout-aware parsing and visual grounding.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Multimodal RAG”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is layout-aware parsing and visual grounding. I would start by parsing: layout detection, table extraction to structured form, OCR with confidence, keep page/region provenance. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
