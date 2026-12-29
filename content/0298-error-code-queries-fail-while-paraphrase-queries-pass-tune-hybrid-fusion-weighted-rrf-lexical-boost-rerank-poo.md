---
title: 'Error-code queries fail while paraphrase queries pass: tune hybrid fusion — weighted RRF, lexical boost, rerank pool depth — with slice-wise Recall@k/nDCG ablation'
group: AI Engineering
order: 298
---

# Error-code queries fail while paraphrase queries pass: tune hybrid fusion — weighted RRF, lexical boost, rerank pool depth — with slice-wise Recall@k/nDCG ablation

> Category: Hybrid retrieval / fusion tuning · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Built from the advanced RAG hybrid-search sweep (seed Sujan Kumar Reddy Vuyyuru, 2026-12-27; creator claims author-claimed/unverified). Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your enterprise support copilot uses BM25 + dense retrieval fused with reciprocal rank fusion (k=60, 50 candidates per arm) and a cross-encoder reranker over the fused top-50. Paraphrase questions answer well, but exact error-code queries (for example ERR_4092, AB-9128) often miss the manual section that contains the code, and support says hybrid made identifier search worse than the old keyword search. Diagnose why, tune the fusion, and prove the fix with an ablation that does not regress paraphrase quality, latency or cost.

## Angle

RRF k interacts with pool depth and systematically privileges dual-arm agreement over single-arm excellence; identifier queries are single-arm (BM25-only) wins, so fix analyzer tokenization first, then tune weighted RRF / lexical boost / pool depth on query-class slices, not aggregate metrics

## Model solution — key points

- Reproduce by slice before tuning anything. Build a labelled set stratified by query class — exact identifier (error code, SKU, policy number), paraphrase/semantic, negation, and mixed — with gold passages, and report Recall@k and nDCG@k per slice plus the rank of the gold passage in each arm separately. Aggregate recall hides the failure: paraphrase wins mask identifier losses. Check where the gold passage dies: not in either pool, in a pool but fused out of the rerank top-50, reranked down, or retrieved but not cited. Each death point has a different fix.

- Check the analyzer before the fusion maths. BM25 only finds ERR_4092 or AB-9128 if index-time and query-time analyzers keep it one token; underscore/hyphen splitting, stemming or stopword rules silently defeat the exact-match arm you added hybrid for. Test with a fixed identifier suite per corpus, add dual fields (analyzed + exact/keyword) or code-aware token filters, and preserve hex/underscore/hyphenated codes. No fusion weight recovers a term that was never indexed.

- Do the k-by-pool arithmetic. With k=60 and a 50-deep pool per arm, a chunk ranked 50th in both arms scores 2/110 = 0.01818, beating a chunk ranked 1st in BM25 alone at 1/61 = 0.01639. Large k relative to pool size privileges dual-arm agreement over single-arm excellence — exactly wrong when the answer is an exact code only BM25 finds or a paraphrase only dense finds. k, per-arm pool depth and rerank depth are one joint tuning problem, not three defaults. Note k=60 comes from Cormack et al. fusing many TREC runs, not two hybrid arms.

- Tune fusion with the slice eval as the objective. Options in order: weighted RRF, sum of w_i/(k+rank_i), raising the lexical weight for identifier-like queries (detect code-shaped tokens and boost/route); smaller k to sharpen top-rank differences; deeper per-arm pools so a rank-51 gold passage is not zeroed by a 50-deep cutoff (pool depth is a recall decision); and, once labelled queries exist, convex combination alpha*normalize(BM25)+(1-alpha)*normalize(dense), which Bruch et al. find beats RRF in- and out-of-domain — but mind batch-dependent min-max normalization, where the same doc+query scores differently in a different candidate set. Route by query shape rather than one global weight if slices disagree.

- Protect the rerank pool from duplicates while you deepen it. Near-duplicate ticket resolutions can fill the fused pool and crowd out the manual; apply cluster dedupe, per-document/per-source caps or MMR after fusion and before the cross-encoder, keeping the most authoritative representative. Deepening the pool without diversity selection mostly buys more copies.

- Guard latency and cost explicitly. Deeper pools and deeper rerank raise p95 latency and token spend; report the depth-quality-latency curve per slice, keep identifier routing cheap (lexical boost is free; rerank depth is not), and set the budget as p95 retrieval latency plus tokens per supported answer. Adaptive depth — skip or shallow-rerank when the top fused score is decisive — is an option, measured, not assumed.

- Ship behind an ablation table and a canary. Rows: BM25 only, dense only, RRF k=60, weighted RRF, convex alpha, each with/without analyzer fix and diversity selection; columns: identifier/paraphrase/negation Recall@k and nDCG@k, citation support rate, abstention precision, p95 latency, tokens per supported answer. Promote only if identifier slice improves without paraphrase regression beyond a pre-agreed margin; monitor slice metrics in production because corpus change can break tuned fusion.

## Diagram

```text
Identifier slice Recall@k low, paraphrase fine
  -> trace gold rank: analyzer? arm pool? fusion? rerank?
  -> fix analyzer (ERR_4092 one token)
  -> weighted RRF / lexical boost by query shape, pool depth
  -> dedupe/caps/MMR -> rerank -> per-slice ablation + canary
```

## Worked example

Hypothetical numbers, labelled as such: 400 labelled queries, 100 per class. Baseline RRF k=60, pools 50/50: identifier Recall@10 0.61, paraphrase 0.88, aggregate 0.79 — the aggregate looked fine. Diagnosis: 18 identifier gold passages were BM25 rank 1-3 but fused below rerank cutoff (dual-arm chunks outscored them), and 9 codes were split by the analyzer. After analyzer fix + weighted RRF (lexical weight 1.6 on code-shaped queries) + pools 80/50 + per-document cap 2: identifier Recall@10 0.86, paraphrase 0.87, p95 retrieval latency +35ms, tokens per supported answer flat. Numbers invented; slice-first diagnosis and joint k/pool tuning are the lesson.

## Alternates

- **Replace RRF with convex combination everywhere.** Labelled queries exist and alpha tuning is sample-efficient per Bruch et al.; loses when normalization is batch-dependent or the corpus drifts, so keep RRF as the measured baseline and compare per slice.

- **Route identifier queries to BM25-only with exact-match boost.** Code-shaped queries are cleanly detectable and the manual is the authority; loses mixed queries (code plus symptom description), which still need dense recall — route by shape with a hybrid fallback.

## Traps

- Tuning k or weights on aggregate Recall@k — paraphrase wins hide identifier collapse.

- Raising rerank depth to fix a fusion/pool problem: the gold passage never entered the pool.

- Forgetting the analyzer: ERR_4092 split into err + 4092 defeats BM25 before fusion starts.

- Treating k=60 as canonical for two-arm hybrid; it was tuned fusing many TREC runs.

- Deepening pools without dedupe/caps, so duplicates consume the extra slots and latency.

## Follow-ups

**1. Your weighted RRF fixes identifiers but paraphrase nDCG drops. What now?**

Route weights by detected query shape (code-shaped tokens get lexical boost, natural language keeps balanced weights); report both slices and choose per-shape optima instead of one global compromise.

**2. Why can min-max normalized convex fusion behave inconsistently in production?**

Normalization is batch-dependent: the same doc+query gets a different fused score depending on the candidate set's min/max, so tuned alpha stops meaning what it meant; use fixed normalization statistics or RRF/weighted RRF if stability matters.

**3. The gold passage is rank 51 in both arms. Which knob fixes it?**

Pool depth, not k or rerank depth: outside both pools it contributes zero. Deepen per-arm pools (with diversity caps) and measure the recall/latency trade-off.

**4. How do you stop five copies of one ticket crowding out the manual?**

Near-duplicate clustering plus per-document/per-source caps or MMR after fusion, before rerank; keep the authoritative/freshest representative and cite it; measure duplicate share and distinct-source coverage.

**5. Negation queries ('does not support X') retrieve the opposite passage. Fix?**

Dense embeddings place negated and affirmative text close; lexical arm and cross-encoder rerank carry negation, plus negation-slice eval and possibly query rewriting — measure the slice separately.

**6. How do you prove the fix did not just overfit your labelled set?**

Hold out queries by time and source, keep the ablation per slice, canary with production slice metrics (identifier recall proxy, citation support, abstention precision), and re-tune on corpus change.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Slice-first diagnosis (identifier/paraphrase/negation, death-point tracing) | 20 |

| Analyzer/tokenization for identifiers | 15 |

| k-by-pool-depth maths and weighted RRF / lexical boost / convex trade-off | 25 |

| Diversity selection (dedupe/caps/MMR) before rerank | 10 |

| Latency/token guardrails and depth-quality curve | 10 |

| Ablation design, canary, overfitting/corpus-drift monitoring | 20 |

## Closing

Hybrid search fails by slice, not in aggregate. My first move is a labelled eval split by query class — identifier, paraphrase, negation — with gold-passage rank traced through each arm, fusion and rerank, so I know where the answer dies. Then I check the analyzer, because a split error code defeats BM25 before fusion starts. The fusion maths matters: with k=60 and shallow pools, dual-arm mediocrity outscores single-arm excellence, which is precisely the identifier case, so I tune weighted RRF or lexical boost, pool depth and rerank depth jointly, add dedupe and source caps so deeper pools buy diversity not copies, and consider convex combination once labels exist. Everything ships behind a per-slice ablation with latency and token guardrails, because a fix that regresses paraphrase or p95 is not a fix.

## Sources

- Practice-style question built from the advanced RAG hybrid-search sweep: Sujan Kumar Reddy Vuyyuru seed, 2026-12-27, plus fusion-tuning creator posts (claims author-claimed/unverified). No company attribution. — https://lnkd.in/p/duFyEhSJ

- Cormack, Clarke & Büttcher, Reciprocal Rank Fusion, SIGIR 2009 — https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf

- Bruch, Gai & Ingber, An Analysis of Fusion Functions for Hybrid Retrieval, ACM TOIS 2023 — https://ar5iv.labs.arxiv.org/html/2210.11934

- Patel et al., ACORN filtered ANN — https://arxiv.org/html/2403.04871v1
