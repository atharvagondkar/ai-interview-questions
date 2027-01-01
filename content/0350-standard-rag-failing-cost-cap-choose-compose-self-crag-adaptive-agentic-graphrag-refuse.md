---
title: 'Standard RAG keeps failing and finance capped cost per query: choose and compose Self-RAG, CRAG, Adaptive, Agentic or GraphRAG — and say what you refuse to add'
group: Latest — Dec 2026 update
order: 350
---
# Standard RAG keeps failing and finance capped cost per query: choose and compose Self-RAG, CRAG, Adaptive, Agentic or GraphRAG — and say what you refuse to add

> System design · practice-style, company — · RAG patterns sweep 2026-12-31

## Definition

**Practice-style question (company —, not reported as asked anywhere). Your
standard RAG system (embed → retrieve top-k → generate) is failing in
production and finance has imposed a hard cost cap per query. Leadership
has seen a listicle of "10 RAG patterns" — Standard, Agentic, Memory,
Self-RAG, Adaptive, Corrective/CRAG, Attention-Based, Hybrid/KG,
Cost-Constrained, Explainable — and wants to know which one to buy. Your
job: diagnose the failure first, then choose and *compose* patterns under
the cap, with escalation triggers and an explicit refusal list.**

> Evidence note: seed Palanisamy Ramasamy, https://lnkd.in/p/dBVAHG2g
> (framing only, nothing copied, author claims unverified; the post carries
> vendor promotion and the same 10-pattern list in the same order was posted
> months earlier by others — a circulating template, not an original
> taxonomy). Only Self-RAG (Asai et al. 2023), Adaptive-RAG (Jeong et al.
> 2024) and CRAG (Yan et al. 2024) are canonical named methods; agentic,
> memory, attention-based, cost-constrained and explainable are families or
> design goals. The patterns mix axes and are not mutually exclusive.
> Hypothetical numbers below are labelled. Existing bank coverage
> cross-linked, not re-taught: agentic RAG 0155/0173/0195, hybrid
> vector+graph 0220, citation audit 0312/0321, multi-tenant cost targets
> 0033. There was previously no Self-RAG/CRAG/Adaptive/memory/GraphRAG
> selection question in the bank — this is that question.

## Answer points

- **Diagnose before naming patterns.** Split failures by stage on a labelled
  sample: retrieval recall (right chunk never retrieved), ranking (retrieved
  but buried), evidence quality (retrieved chunks stale/contradictory),
  generation (unsupported claims despite good evidence), routing (simple and
  hard queries treated identically), and cost shape (mean vs tail spend).
  Each failure class maps to a different component; buying a pattern without
  the split is how teams end up with GraphRAG fixing a chunking bug.
- **Reject the pick-one framing, politely and precisely.** Adaptive decides
  how much retrieval, hybrid search decides what is retrieved, CRAG grades
  whether evidence is usable, Self-RAG-style critique checks whether claims
  are supported, agentic loops plan multi-step search, GraphRAG answers
  relationship/global questions, memory carries user state, citations make
  answers auditable, and cost-constrained is the budget all of them spend
  from. They compose; the design is the composition per query class.
- **Default composition under a cap:** adaptive router (no-retrieval /
  single-step / multi-step by complexity + risk + budget class) → hybrid
  retrieval (BM25 + dense, RRF fusion) → cross-encoder rerank at a depth
  the cap funds → corrective gate grading evidence (good → generate; weak →
  one priced retry; bad → abstain/escalate) → context assembled by
  utility-per-token knapsack → model tier by risk class → claim-level
  citation verification where risk justifies it. Meter actual dollars per
  component per query against the cap.
- **CRAG vs Self-RAG, correctly distinguished.** CRAG grades *retrieval
  before generation* with an external evaluator and branches
  correct/incorrect/ambiguous (refine, re-search, blend) — plug-and-play, no
  generator retraining. Self-RAG trains reflection tokens into the model
  (Retrieve / ISREL / ISSUP / ISUSE) so it decides retrieval need and grades
  its own support — a training method, not a prompt. Most production
  "Self-RAG" is an external grader; say so, and price it as a grader.
  They compose: gate the evidence in, critique the claims out.
- **Adaptive routing is the cost lever, with honest limits.** Jeong et al.:
  complexity routing matched always-multi-step quality at ~44% of its time,
  but classifier accuracy was only ~55% and oracle routing would score far
  higher — so misroutes must be priced (cheap route → gate fails → funded
  corrective retry) and router quality monitored by class. Uniform
  workloads should refuse the router entirely.
- **Agentic and GraphRAG are escalation-only.** Agentic loops earn their
  cost on multi-hop, multi-source, tool-using workflows with an eval
  harness and a permission model; on single-hop Q&A they multiply latency,
  token spend and nondeterminism for no measured gain. GraphRAG earns its
  indexing cost (an LLM pass over every chunk) when relationship or
  corpus-wide sensemaking questions dominate the failure log; for lookup QA
  it is an expensive way to answer what hybrid search already answers.
  Memory only with a multi-turn personalisation case plus consent,
  retention and cross-user leakage design.
- **The cap is enforced per query at the tail, judged per successful
  task.** Budget classes by risk; retry/escalation rate as an SLO;
  degrade ladder priced in advance (rerank depth → context size → model
  tier → sampled verification; regulated verification last); abstention
  routed to humans is a cost, so a too-tight cap can raise total spend.
- **Prove it with ablation.** Labelled queries by class; quality and
  cost-per-successful-task Pareto for standard vs composed; remove one
  component at a time — every pattern must pay rent, and the refusal list
  is revisited only when the failure log changes.

## Diagram

```text
Failure split -> router (budget class) -> hybrid + rerank -> corrective gate
                     ^                        | good: knapsack context -> generate -> verify citations
                     |                        | weak: one priced retry    | bad: abstain / escalate
              quality + $ per class <---- meter actual vs cap (tail, not mean)
Refused until failure log demands: agentic loop, GraphRAG, memory
```

## Worked example and maths

Hypothetical: 1M queries/month, hard cap $0.01/query standard class;
small model $0.50/$1.50 per M in/out, frontier $3/$15. Current naive
system — frontier model, 12×400-token chunks, no router/gate — ≈
(5,200×3 + 400×15)/10^6 ≈ $0.0216/query, 2.2× over cap, and still failing
because 40% of sampled failures are bad-evidence generation (fixable by a
gate) and 35% are ranking failures (fixable by hybrid+rerank), while only
5% are multi-hop. Composition: 60% FAQ class small model + 4 chunks ≈
$0.0016; 35% standard hybrid+rerank+knapsack context ≈ $0.0031; 5%
hard/regulated frontier + corrective retry + full citation verification ≈
$0.019 funded from a $0.05 regulated cap. Blended ≈ $0.003/query inside
cap, spend concentrated where failures were measured.

$$C(q) = C_{\text{route}} + C_{\text{retrieve}} + C_{\text{rerank}} + \frac{T_{\text{in}} p_{\text{in}} + T_{\text{out}} p_{\text{out}}}{10^6} + C_{\text{verify}} + C_{\text{retry}} \le C_{\text{cap}}(\text{class})$$

$$\max \sum_i x_i u_i \ \text{s.t.}\ \sum_i x_i t_i \le T_{\text{budget}}, \qquad \text{greedy by } u_i/t_i \text{ (utility per token, diversity-penalised)}$$

## Decision table

| Measured failure | Compose in | Refuse |
|---|---|---|
| Right chunk never retrieved | Hybrid search, chunking fix, candidate widening | Agentic loop over a broken index |
| Retrieved but buried | Cross-encoder rerank, utility-per-token assembly | Bigger context window paid on every query |
| Stale/contradictory evidence used | Corrective gate + priced retry/abstain | Self-critique alone — claims can be fluent over bad evidence |
| Unsupported claims, good evidence | Claim-level citation verification; grader-style critique | Post-hoc citations without entailment check |
| Simple queries subsidise hard ones | Adaptive routing + budget classes | Uniform frontier generation |
| Relationship/global questions dominate | GraphRAG / bounded graph hop | Graph indexing for lookup QA |
| Multi-hop tool workflows | Agentic loop with evals + permissions | Agentic loop for single-hop FAQ |

## Follow-ups with pointers

- Finance halves the cap — what goes first? → Priced degrade ladder:
  rerank depth, context size, model tier, sampled verification; regulated
  citation verification and the corrective gate on high-risk class go last;
  abstention rate is the guardrail metric.
- Gate grades evidence bad but cap cannot fund a retry? → Risk class
  decides: regulated abstains/escalates, low-stakes answers with an
  explicit uncertainty surface; never silently generate from graded-bad
  evidence; log it as cap-induced abstention cost.
- Leadership insists on GraphRAG because a vendor demoed it? → Ask which
  failure-log slice it fixes; run it shadow on that slice; indexing cost
  amortised per query must beat hybrid+rerank on the same labelled set.
- Router is only ~55% accurate in the paper — still worth it? → Yes if
  misroutes are priced and caught by the gate; invest in router features;
  oracle gap is the roadmap, not a refutation.
- How is "explainable" measured, not asserted? → Citation precision/recall
  (ALCE-style entailment), retrieval trace (used vs excluded sources and
  why), replayable evidence store; a reasoning trace is generated text,
  not proof.
- Memory was in the listicle — where is it? → Refused until a multi-turn
  personalisation case exists; then consent/retention/deletion and
  cross-user isolation design come before the feature.
- What breaks first at 10× volume? → Reranker/gate evaluator throughput
  and retry-tail spend; cache by query class, batch evaluators, tighten
  budget classes by measured gate-pass rates.

## Alternates

- **Standard RAG + hybrid/rerank only, no gate/router:** correct when the
  corpus is curated, workload uniform and failures are pure ranking —
  cheapest composition that clears the floor.
- **Managed RAG service composition:** buy retrieval/rerank/guardrails per
  cloud and build only router + cap enforcement + metering; the cap logic
  is yours on every cloud regardless.
- **Long-context instead of retrieval for a bounded corpus:** viable when
  the corpus fits and updates are rare; price it per query forever vs
  retrieval, and test lost-in-the-middle behaviour on your own questions.

## Traps

- Picking one pattern from the listicle instead of composing per failure
  class
- Calling an external grader "Self-RAG" and implying trained reflection
- Buying GraphRAG/agentic before fixing chunking and hybrid recall
- Enforcing the cap on the mean while retries breach it at the tail
- Citation theatre: citations attached but never entailment-checked
- Router with no misroute pricing or per-class quality monitoring
- Memory added without consent/retention/leakage design
- Quoting listicle/vendor percentages (unsourced lifts, hallucination-drop
  claims) as expected gains

## Deployment — AWS / GCP / Azure

Router/orchestration: Bedrock routing + Step Functions, Gemini platform
routing + Cloud Run/Workflows, Foundry model router + Azure Functions.
Hybrid retrieval + rerank: OpenSearch + Bedrock Knowledge Bases, Vertex AI
Search/AlloyDB + ranking, Azure AI Search hybrid + semantic ranker. Graph
hop if justified: Neptune, Spanner Graph, Cosmos DB Gremlin. Gate and
verification: Bedrock Guardrails / Model Armor / Azure AI Content Safety
plus a custom evaluator. Metering vs cap and abstain/human queues are
built in your layer on all three clouds — no managed service enforces a
hard per-query dollar cap across routing, retrieval, retries and
verification for you. Verify tier/region/GA per feature before quoting.

## Rubric /100

Failure diagnosis before pattern names 20 · correct composition with
CRAG/Self-RAG/Adaptive distinctions 25 · cap maths (knapsack
utility-per-token, tail enforcement, cost per successful task) 20 ·
refusal list + escalation triggers 15 · evaluation/ablation plan 10 ·
deployment and failure modes 10.

## Sources

- Asai et al. 2023, Self-RAG — https://arxiv.org/abs/2310.11511
- Jeong et al. 2024, Adaptive-RAG — https://arxiv.org/abs/2403.14403
- Yan et al. 2024, CRAG — https://arxiv.org/abs/2401.15884
- Edge et al. 2024, GraphRAG — https://arxiv.org/abs/2404.16130
- Gao et al. 2023, ALCE — https://arxiv.org/abs/2305.14627
- Seed (framing only): https://lnkd.in/p/dBVAHG2g
