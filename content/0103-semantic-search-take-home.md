---
title: Semantic search take-home
group: Forward Deployed Engineering
order: 103
---
# Semantic search take-home

> Category: Take-home / RAG · Difficulty: medium · Company: OpenAI (FDE) · Status: single report · Sourcename: OpenAI FDE reports (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Take-home: build semantic search over a document corpus. What do you build, evaluate and present?

## Solution

### Points

- Scope: ingestion, chunking, embeddings, hybrid search, simple UI/API; document choices and cuts.
- Eval: hand-labelled query set (30–50), recall@k / MRR vs BM25 baseline; failure examples analysed.
- Polish where it counts: latency, empty-result behaviour, citation/snippet quality.
- Present: demo, metrics, what you'd do with another week (reranking, feedback, permissions).

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is working slice + honest eval beats feature sprawl.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Document corpus
      |
      v
Ingestion --> chunking --> embeddings --> vector index
                                              |
Query --> hybrid search (semantic + keyword) -+
      |
      v
Ranked snippets with citations; empty-result behaviour
      |
      v
Eval: 30-50 hand-labelled queries
recall@k / MRR vs BM25 baseline; failure cases analysed
      |
      v
Present: demo + metrics + next week (rerank, feedback, ACLs)
```

## Deep dive — derivations, edge cases and decision rules

A strong take-home shows you understand why each component exists. Embeddings place query and chunk in a shared vector space where cosine similarity, $\cos\theta = (q\cdot d)/(\lVert q\rVert\lVert d\rVert)$, proxies semantic relatedness; with normalised vectors this reduces to a dot product, which is what makes approximate nearest-neighbour indexes fast. Lexical BM25 scores term matches with saturation and length normalisation:

$$\text{BM25}(q,d)=\sum_{t\in q} \text{IDF}(t)\,\frac{f(t,d)(k_1+1)}{f(t,d)+k_1\left(1-b+b\frac{|d|}{\text{avgdl}}\right)}$$

The two fail differently: embeddings miss exact identifiers, rare names and negation; BM25 misses paraphrase. Hybrid retrieval with reciprocal rank fusion, $\text{RRF}(d)=\sum_{\text{rankers}} 1/(60+\text{rank}(d))$, combines them without needing comparable score scales — a detail worth naming because naive score averaging is a common take-home bug. Chunking is a bias–variance trade: chunks that are too small lose the context that disambiguates them (a pronoun, a table header), chunks that are too large dilute the embedding across topics and waste the reader's attention; overlap and attaching document title/section metadata to each chunk are cheap mitigations. Evaluation needs the same rigour: recall@$k$ asks whether the right chunk is retrieved at all, MRR rewards ranking it first, and nDCG handles graded relevance. With only $40$ labelled queries, a recall@10 difference of $0.80$ versus $0.85$ is two queries — report a confidence interval or bootstrap, and slice failures by type (exact-match, paraphrase, multi-hop, no-answer) rather than quoting one average. Approximate indexes add their own recall ceiling: measure ANN recall against brute-force exact search on a sample, or you cannot tell index error from model error.

**Hypothetical worked example (invented figures).** Corpus: $120{,}000$ support documents chunked into $480{,}000$ chunks; traffic $25{,}000$ queries/day. BM25 alone: recall@10 $=0.71$ on your labelled set. Dense alone: $0.78$. Hybrid RRF: $0.84$. Adding a cross-encoder reranker over the top $50$ lifts nDCG@10 from $0.62$ to $0.69$ but adds $180$ ms p50 latency and, at a hypothetical $\$0.0009$ per reranked query, costs $25{,}000\times0.0009=\$22.50$/day, about $\$8{,}200$/year. Is it worth it? Suppose each query that ends in a successful self-serve resolution saves $\$4.10$ of support handling, and the reranker's ranking improvement converts an extra $1.1\%$ of queries to resolutions: $275$ extra resolutions/day $\times\$4.10=\$1{,}127.50$/day of value against $\$22.50$ cost — overwhelmingly worth it. Break-even conversion lift is tiny: $\$22.50/(25{,}000\times4.10)=0.022\%$, i.e. about $6$ extra resolutions per day. The real constraint is latency, not money: if the product's p95 budget is $800$ ms and retrieval plus generation already consume $650$ ms, the reranker's $180$ ms p50 (say $320$ ms p95) breaks the budget, so the decision becomes reranking top $20$ instead of $50$, or a smaller reranker. Sensitivity: at $2{,}500$ queries/day instead of $25{,}000$, annual reranker cost falls to about $\$820$ and break-even is under one extra resolution per day — cost arguments against reranking rarely survive arithmetic; latency and operational complexity are the honest objections.

Probes: "Your demo query worked; what breaks?" Show your failure slice table unprompted — interviewers trust candidates who bring their own bad examples. "Why not embed whole documents?" Dilution plus context-window cost at answer time; demonstrate with an ablation if time permits. "Documents update hourly." Incremental indexing, deletion handling and stale-chunk eviction; a take-home that only does batch ingestion should say so. "Some documents are permission-restricted." Filter by ACL at retrieval time, not after generation, or snippets leak. "No relevant document exists." A calibrated no-answer path beats returning the least-bad chunk with confidence.

Decision rules: if hybrid recall@10 does not beat the better single ranker by at least $3$ points on labelled queries, then simplify and debug fusion before adding components; if exact-identifier queries exceed roughly $15\%$ of traffic, then BM25 (or a keyword boost) is mandatory regardless of embedding quality; if reranker p95 latency pushes total p95 over budget, then cut rerank depth before cutting the reranker entirely; if labelled queries number under $30$, then present metrics as directional with intervals, and spend remaining time on failure analysis instead of chasing another point of recall.

### Sources

- Thakur et al., BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models: https://arxiv.org/abs/2104.08663
- BEIR benchmark code and datasets (UKP Lab): https://github.com/UKPLab/beir

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

working slice + honest eval beats feature sprawl

## Follow Up Chain

- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Scope: ingestion, chunking, embeddings, hybrid search, simple UI/API; document choices and cuts. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to working slice + honest eval beats feature sprawl; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Eval: hand-labelled query set (30–50), recall@k / MRR vs BM25 baseline; failure examples analysed. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Polish where it counts: latency, empty-result behaviour, citation/snippet quality. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where working slice + honest eval beats feature sprawl needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Semantic search take-home”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is working slice + honest eval beats feature sprawl. I would start by scope: ingestion, chunking, embeddings, hybrid search, simple UI/API; document choices and cuts. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
