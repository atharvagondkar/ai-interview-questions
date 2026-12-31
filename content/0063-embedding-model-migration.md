---
title: Embedding model migration
group: AI Engineering
order: 63
---
# Embedding model migration

> Category: RAG / infra · Difficulty: hard · Company: Capgemini (claimed by author, unverified) · Status: reported-claimed · Sourcename: Chandra Sekhar, 2026-12-29, https://lnkd.in/p/djW7Cy4v — author claims this was asked at Capgemini; that attribution is unverified, handbook promotion flagged. Question and solution below were authored for this bank before the seed post; nothing here is leaked material.

> Status tags distinguish reported questions from practice-style questions. Reported-claimed items carry the author's company claim, labelled unverified; nothing here is leaked material.

## Prompt

Migrate a production vector index to a new embedding model without downtime or quality regression.

## Solution

### Points

- Never mix embeddings from two models in one index — dual-write/dual-index during migration.
- Backfill offline, incremental catch-up for new docs, shadow queries comparing recall on golden set.
- Cutover by tenant/cohort with rollback to old index; monitor recall/faithfulness slices.
- Cost plan: double storage/compute during migration, decommission date for old index.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is dual-index, backfill, cutover on evidence.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Documents -> dual-write
        |              |
        v              v
[Old index:      [New index: new embedding model;
 old embeddings]  backfill offline + catch-up]
        |              |
        v              v
Live traffic    Shadow queries: recall on golden set
        |              |
        +-------> Cutover by tenant/cohort
                        |
                  Monitor recall/faithfulness;
                  rollback = old index
Never mix two models' embeddings in one index
Double storage/compute budgeted; decommission date set
```

## Deep dive — derivations, edge cases and decision rules

Embeddings from different models live in different vector spaces with different geometries, dimensions, and similarity distributions; a cosine similarity between a new-model query vector and old-model document vectors is meaningless even if dimensions coincidentally match, because the coordinate bases are unrelated. Hence the dual-index rule is not caution but mathematics: during migration every document exists in both spaces, queries are embedded by the model matching the index they search, and cutover switches both together. Sizing the migration: backfill cost is corpus size divided by embedding throughput, storage per index is

$$N \times d \times \text{bytes}$$ (times ANN index overhead, often 1.3–2× raw vectors for graph indexes), and the dual-write window must cover backfill duration plus catch-up for documents created or updated during it. Incremental catch-up is a change-data-capture problem: snapshot at time $t_0$, backfill the snapshot, then replay the change log from $t_0$ until lag reaches zero; without a reliable change log or updated-at watermark, you cannot prove completeness, and silently missing recent documents is the classic migration bug. Validation must compare retrieval quality, not embedding similarity: run shadow queries (same golden queries against both indexes), compare recall@k against labelled relevance, rank correlation of top results, and downstream answer quality, sliced by tenant/document type/language — a new model that wins on average but loses on, say, non-English or code content will regress those users at cutover. Dimension changes interact with cost: a new model with $d = 3{,}072$ vs old $1{,}536$ doubles storage and ANN compute per query; Matryoshka-trained embeddings allow truncating to fewer dimensions with graceful quality loss, so evaluate recall at truncated sizes before paying for full dimension.

**Hypothetical worked example.** Corpus 20M chunks, old model $d=1{,}536$ FP16: raw vectors $20\text{M} \times 1536 \times 2 = 61$ GB, ~90 GB with index overhead. New model $d=3{,}072$: 123 GB raw, ~180 GB indexed; dual-index period carries ~270 GB total. Backfill throughput: embedding API or self-hosted encoder at 5,000 chunks/s gives $20\text{M}/5{,}000 = 4{,}000$ s $\approx$ 67 minutes — fast; at 500 chunks/s (rate-limited API) it is 11 hours, during which dual-write must capture all updates: if update rate is 50k chunks/day, catch-up replay is trivial, but the *window* for bugs is 11 hours of dual-write correctness. Cost sensitivity: API embedding at a hypothetical USD 0.02 per million tokens with 200 tokens/chunk $= 4$B tokens $=$ USD 80 one-off — negligible; self-hosting shifts cost to GPU hours but similar magnitude. The real cost is double storage/compute during overlap and engineering attention, so the crossover decision is rarely "can we afford to migrate" but "is measured recall gain worth migration risk": if shadow eval shows recall@10 improving 84% to 86% overall but dropping 3 points on a key slice, the correct move may be hybrid routing or waiting for a better model. Truncation sensitivity: if new model at $d=1{,}024$ truncated retains 85.7% recall vs 86% full, storage falls to one-third of full new index — often the sweet spot.

**Edge cases and probes.** Query-side migration is half the system: cached query embeddings, precomputed recommendations, and clustering/dedup built on old vectors all invalidate at cutover. Hybrid search complicates cutover: BM25 side is unchanged, but fusion weights tuned for old dense scores need re-tuning for new score distributions. Chunking changes bundled with embedding changes confound evaluation — migrate one variable at a time or you cannot attribute regressions. Deleted documents must be deleted from both indexes (privacy), and dual-write must handle deletes and ACL changes, not just inserts. Rollback plan: keep old index warm until cutover cohorts pass guardrails for an agreed window (e.g. 2 weeks), with a flag flip back; decommissioning old index is a separate, dated decision. Tenant-by-tenant cutover contains blast radius but doubles query-path complexity; cohort by traffic percentage with per-cohort quality dashboards is usually enough. ANN index build time for the new index (graph construction) can exceed embedding time; include it in the schedule and verify recall of the approximate index against brute force on a sample, since ANN parameters tuned for old geometry may underperform on new.

**Decision rules.** Never mix models in one index; dual-write plus dual-index with CDC/watermark-proven completeness before any cutover. Gate cutover on shadow-query recall@k and answer quality per slice, requiring no key slice regressing beyond ~1 point and overall gain justifying the move. Evaluate truncated dimensions if the model supports them; choose the smallest $d$ within ~0.3 points of full recall. Cut over by cohort (e.g. 5% → 25% → 100%) with rollback flag and old index retained at least 2 weeks. Set the old-index decommission date at migration start; indefinite dual-index is how storage bills and confusion compound.

### Sources

- Muennighoff et al., MTEB: Massive Text Embedding Benchmark: https://arxiv.org/abs/2210.07316
- Kusupati et al., Matryoshka Representation Learning: https://arxiv.org/abs/2205.13147

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

dual-index, backfill, cutover on evidence

## Follow Up Chain

- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Backfill offline, incremental catch-up for new docs, shadow queries comparing recall on golden set. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Cutover by tenant/cohort with rollback to old index; monitor recall/faithfulness slices. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around dual-index, backfill, cutover on evidence: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Never mix embeddings from two models in one index — dual-write/dual-index during migration. Separate durable product value (workflow, data, distribution) from model capability you rent.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on dual-index, backfill, cutover on evidence.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Embedding model migration”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is dual-index, backfill, cutover on evidence. I would start by never mix embeddings from two models in one index — dual-write/dual-index during migration. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
