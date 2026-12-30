---
title: 'The correct document reranks #1 with a negative score and your fixed threshold returns empty context: diagnose score semantics and redesign the filter'
group: AI Engineering
order: 326
---
# The correct document reranks #1 with a negative score and your fixed threshold returns empty context: diagnose score semantics and redesign the filter

> Category: RAG debugging / reranking · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4) reporting this exact failure in an enterprise IT support copilot; author claims unverified. Score-semantics facts rest on primary model documentation cited in Sources. Hypothetical numbers labelled.

## Prompt

Your RAG copilot retrieves the right runbook, the cross-encoder reranker ranks it #1 — with a score of −0.4. Your pipeline then applies a fixed relevance threshold and returns empty context, so the model refuses a question the knowledge base can answer. Diagnose why a correct, top-ranked document can score negative, explain what the score actually means for common rerankers, and redesign the filter so this failure class cannot recur silently. State how you would measure the fix.

## Angle

The ranking worked; the units lied. A cross-encoder score is a ranking signal in model-private units — for MS MARCO and BGE rerankers a raw unbounded logit — not an absolute relevance grade. The strong answer separates retention (Top-K by rank) from the answer/abstain gate, calibrates any probability claim on labelled data with true negatives, and adds the missing metric: empty-on-answerable rate at the filter stage.

## Model solution — key points

- **Diagnose the semantics first.** Sentence Transformers MS MARCO cross-encoders return raw logits by default (roughly −10 to +10) unless a sigmoid activation is forced; activation is checkpoint-config-dependent, not library-universal. BAAI BGE rerankers likewise return raw scores (documented example −5.652) with sigmoid only under `normalize=True`. So −0.4 means "below this model's logit-zero point" — a point set by training-data balance — not "irrelevant". Rank #1 among 50 candidates is the trained signal; the sign is not.
- **Sigmoid changes costume, not meaning.** $\sigma(z)=1/(1+e^{-z})$ is strictly monotonic, so ranking is identical before and after; $\sigma(0)=0.5$, hence raw threshold 0 and sigmoid threshold 0.5 are the same filter, and $\sigma(-0.4)\approx0.40$. A sigmoid output is not a probability of relevance unless calibrated on labelled data from your distribution. Name the scale-mismatch variants: threshold 0.5 applied to raw logits (over-strict), threshold 0 applied to sigmoid outputs (no-op).
- **Why distribution shift produces negative rank-1 scores.** Short keyword queries, unusual phrasing, new product vocabulary, long chunks truncated at the reranker's token window (answer-bearing tail unseen), candidate-pool changes, quantisation, checkpoint swaps. The score distribution moves per query type and corpus; a fixed cut therefore deletes a varying, unmonitored slice of correct answers. Vendor scales differ too: pre-v5 Cohere scores are query-dependent normalised ranking scores; Cohere Rerank 5 claims calibrated probabilities (vendor-measured ECE ≈ 0.06) to be re-validated locally; Voyage score semantics are undocumented in primary sources; Jina v3 is listwise, so scores may depend on candidate-set composition. Thresholds never port across models, activations, vendors, or versions.
- **Redesign: two decisions.** Gate 1, retention: Top-K by rank, always, sized by token budget and completeness needs. Gate 2, answering: a separate, measured decision — calibrated top-1 probability, LLM context-sufficiency check, or both — choosing answer vs abstain/clarify/escalate. Log both gates with model id, activation, threshold/config version, top-1 score, and top1–top2 margin. Dynamic supplements (largest-gap cut, relative-to-top rule) may trim context but never replace the abstention gate.
- **Calibrate on data that can prove you wrong.** Golden set with answerable questions, judged negatives, and genuinely unanswerable queries. Cheap start: borderline-pair anchoring (30–50 queries × borderline-relevant document, mean score as reference). Proper: threshold sweep on labelled pairs, operating point chosen by cost asymmetry (empty-context false negative vs noisy-context false positive), precision–recall curve when relevant documents are rare. Probability calibration via Platt scaling (few hundred labels), temperature scaling, or isotonic regression (roughly a thousand-plus), fit on held-out data. Report precision/recall at the chosen threshold — not AUC alone.
- **Measure the filter stage.** Empty-on-answerable rate (answerable queries delivering zero evidence chunks), abstention precision/recall on unanswerable queries, false-abstention rate, all sliced by query type. Add score-percentile drift alarms (top-1 p50, margin, empty-rate) so the next checkpoint swap is a blocked deploy, not an anecdote. Re-derive the gate on any model, activation, chunker, pool-size, or domain change; shadow-evaluate before cutover.

$$ \sigma(z) = \frac{1}{1+e^{-z}}, \quad \sigma(-0.4) \approx 0.40, \quad \text{raw } z>0 \;\equiv\; \sigma(z)>0.5 \;\equiv\; \text{same filter} $$

$$ \text{empty-on-answerable} = \frac{\#\{\text{answerable, zero retained evidence}\}}{\#\{\text{answerable}\}} $$

## Diagram

```text
Query -> retrieve 50 -> rerank: runbook #1 at z = -0.4
                              |
              OLD: fixed threshold z > 0  -> retained = 0 -> refusal
                              |
              NEW: GATE 1 retain Top-K by rank (runbook kept)
                              |
                   GATE 2 calibrated score / sufficiency check
                     |-- pass -> answer with citations
                     |-- fail -> abstain / clarify / escalate
                              |
                   Log model + activation + config version
                   Alarm: empty-on-answerable, top-1 drift
```

## Worked example

Hypothetical worked example (illustrative numbers only): candidate scores for one query are $z = [-0.4, -1.8, -3.1, -4.6, -5.9]$ for ranks 1–5, sigmoid $[0.401, 0.142, 0.043, 0.010, 0.003]$. Raw threshold 0 and sigmoid threshold 0.5 both retain zero documents — the bug. Top-5 retention keeps all five; Platt calibration fit on held-out judged pairs, $P=\sigma(1.6z+0.9)$, maps rank-1 to $\sigma(0.26)\approx0.56$ (passes a 0.5 probability gate) and rank-2 to $\sigma(-1.98)\approx0.12$. On a golden set of 1,000 answerable questions where reranking places evidence in Top-5 for 920, the old filter empties 140 (empty-on-answerable 14%); the redesign delivers evidence for 920 and the sufficiency gate falsely abstains on 30 (3%) while correctly abstaining on 170 of 200 unanswerable questions. Those three numbers — 14% → 0% empty, 3% false abstention, 85% abstention recall — are the fix, stated measurably.

## Alternates

- **Very low safety threshold plus Top-K:** retain Top-K, drop only extreme outliers (for example raw $z$ below a locally derived floor) as a noise guard; simpler than calibration, weaker abstention story.
- **Dynamic gap cut:** retain scores above the largest gap in the sorted list; adapts per query, but retains noise when nothing is relevant, so it still needs the separate gate.
- **Vendor calibrated scores:** adopt a claimed-calibrated reranker and threshold in probability space — only after local reliability-bin validation, and re-validate per version.

## Traps

- Saying "negative means irrelevant" or "0.4 means 40% relevant" without calibration evidence.
- Fixing it by lowering the threshold to −1 or 0.3 by feel — same bug, new constant, still unmeasured.
- Measuring only Recall@K/MRR, which are computed before the filter and cannot see the failure.
- Calibrating on answerable-only data with no judged negatives or no-answer queries.
- Carrying the threshold across a checkpoint, activation, or vendor-version change.
- Conflating retention with abstention again in the redesign — one gate doing both jobs.

## Follow-ups

- The reranker is listwise and scores shift with candidate-set composition: what breaks in your gate?
- Answer-bearing text sits beyond the reranker's 512-token window: threshold problem or chunking problem — how do you tell from logs?
- Short keyword queries empty at 3× the rate of natural questions: per-query-type thresholds or a different retention rule?
- A hard confidence gate passes 100% of your test queries: what have you actually proven about no-answer behaviour?
- How do you shadow-test a new checkpoint's score distribution before cutover?

## Rubric (/100)

- Score semantics correct per model family, activation dependence stated (25)
- Sigmoid monotonicity and threshold equivalence, scale-mismatch variants (15)
- Two-decision redesign: Top-K retention plus separate measured gate (25)
- Calibration method with true negatives and cost-priced operating point (20)
- Filter-stage metrics and drift alarms, re-derivation triggers (15)

## Closing

Rank is the signal the reranker was trained to produce; the raw number is private units. Retain by rank, gate answering separately, calibrate any probability claim on your own labelled data, and alarm on empty-on-answerable — then a negative rank-1 score is a curiosity in the logs, not a silent refusal.

## Sources

- Seed trigger: Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4 — practitioner account, author claims unverified.
- Primary: Sentence Transformers CrossEncoder docs — activation configurable, MS MARCO raw logits, sigmoid preserves ranking. https://www.sbert.net/docs/cross_encoder/pretrained_models.html and https://www.sbert.net/docs/package_reference/cross_encoder/model.html
- Primary: BAAI bge-reranker-v2-m3 model card — raw negative scores, sigmoid only with `normalize=True`. https://huggingface.co/BAAI/bge-reranker-v2-m3/blob/main/README.md
- Primary: Cohere reranking best practices and Rerank 5 calibrated claim (vendor-measured ECE). https://docs.cohere.com/docs/reranking-best-practices and https://cohere.com/blog/rerank-5
- Primary: scikit-learn calibration guide. https://scikit-learn.org/1.7/modules/calibration.html
- Creator corroboration, author claims unverified: Pouya Ataei https://www.linkedin.com/posts/pouya-ataei-ph-d-bb1254ba_ive-spent-a-lot-of-time-lately-tweaking-activity-7412399003973074946-62DG ; Md Nafish Badar https://www.linkedin.com/posts/md-nafish-badar-6b506b24a_deeplearning-llmengineering-mlops-activity-7529963688406163457-rj3h
- Cross-site companion: AI Engineering lesson https://atharvagondkar.github.io/ai-engineering-syllabus/0553-cross-encoder-score-semantics-and-threshold-calibration-raw-logits-sigmoid-vendor-calibrated-scores.html
