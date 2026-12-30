---
title: 'A vendor claims calibrated reranker scores — 0.7 means 70%: validate the claim on your corpus and set the answer/abstain policy'
group: AI Product Manager
order: 327
---
# A vendor claims calibrated reranker scores — 0.7 means 70%: validate the claim on your corpus and set the answer/abstain policy

> Category: AI PM / vendor evaluation · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the calibrated-score claim pattern is real — Cohere Rerank 5 claims "0.7 means a 70% chance the document is useful" with vendor-measured ECE ≈ 0.06 (primary vendor source in Sources); that figure is a vendor claim measured on vendor judgements until re-validated on your corpus. Triggered by the reranker-threshold seed sweep (Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4). Hypothetical numbers labelled.

## Prompt

A reranker vendor tells you its scores are now calibrated probabilities: 0.7 means a 70% chance the document is useful, so you can finally threshold safely — answer above 0.7, abstain below. Your support copilot currently retains Top-K by rank and abstains via a separate sufficiency check. Do you adopt the vendor threshold? Design the validation that would justify it on your corpus, set the answer/abstain policy and its economics, and state what you require contractually and operationally before rollout.

## Angle

Calibration is a property of a model *on a distribution*, not a property of a model. The vendor measured theirs on their judgements; your corpus, query mix, and definition of "useful" differ. The strong answer treats 0.7 as a hypothesis, tests it in local reliability bins per slice, prices false abstention against wrong answers, and only then writes policy — with version-change protection, because a threshold is only valid inside the model version that produced it.

## Model solution — key points

- **Interrogate the claim's provenance.** Calibrated on whose judgements, which domains, what definition of useful, what error metric? Cohere's Rerank 5 claim cites ECE ≈ 0.058 on human judgements and ≈ 0.057 on NIST TREC-DL — respectable, and still not your IT tickets, your policy corpus, or your short-keyword query slice. Contrast with the prior generation: pre-v5 scores were documented as query-dependent normalised ranking scores, explicitly not probabilities. A version boundary changed the units; any threshold carried across it is void.
- **Validate locally in reliability bins.** Build a golden set: answerable questions with judged useful/not-useful query–document pairs, plus genuinely unanswerable queries and true negatives — without negatives, calibration in the abstention region is untestable. Bucket pairs by vendor score (0.5–0.6, 0.6–0.7, 0.7–0.8, 0.8–0.9, 0.9–1.0) and compare observed useful-rate per bucket against the claimed probability; compute ECE on your data. Slice by query type (short keyword vs natural question), corpus segment, and language — aggregate calibration routinely hides a miscalibrated slice that is exactly your highest-volume intent. Sample-size honesty: a bucket with 40 pairs cannot certify 70% ± 3%; report intervals, not points.
- **If miscalibrated, recalibrate — do not just move the threshold by feel.** Fit Platt scaling or isotonic regression mapping vendor score to local probability on a held-out split, then threshold in local probability space. If the vendor score is rank-useful but probability-meaningless on your data, keep Top-K retention plus the sufficiency gate and treat the score as ranking only — that is a legitimate outcome of the evaluation, not a failure of it.
- **Price the policy.** Answer/abstain is an economic decision: expected cost $= P(\text{false abstention}) \cdot C_{\text{unanswered}} + P(\text{answer on weak evidence}) \cdot C_{\text{wrong answer}}$, plus escalation staffing and token costs. A 0.7 gate that abstains on 12% of answerable questions to avoid wrong answers on 2% may be right for regulated advice and wrong for an internal copilot with a human fallback. Set the operating point from the labelled sweep by surface risk tier: fail open (Top-K, cited answer, easy escalation) versus fail closed (validated bar, honest abstention with a staffed path). Completeness vs noise enters here too: retaining Top-K for context while gating the *answer* on calibrated evidence separates the two decisions the old single threshold conflated.
- **Empty-result UX is part of the policy.** An abstention must say what was searched, offer a clarifying question or reformulation, and route to a human with the retrieved evidence attached. Silent empty — the failure where a fixed threshold deleted the top-ranked correct document — is the outcome this policy exists to prevent; measure empty-on-answerable and false-abstention rates as launch metrics, not afterthoughts.
- **Contract and operations.** Require: model-version pinning or advance notice of version changes with a re-validation window; score-semantics documentation per version; the right to shadow-evaluate new versions on your golden set before cutover. Operationally: threshold and model version deployed as one versioned config, score-percentile and abstention-rate drift alarms per slice, automatic rollback on empty-rate breach, re-validation on corpus or query-mix change. A vendor who will not commit to change notice is asking you to threshold on a moving scale.

$$ \text{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{n} \bigl| \text{useful-rate}(B_m) - \text{mean claimed probability}(B_m) \bigr| $$

$$ \text{answer if } P_{\text{local}}(\text{useful} \mid \text{score}) \cdot V_{\text{correct}} > \bigl(1 - P_{\text{local}}\bigr) \cdot C_{\text{wrong}} + C_{\text{escalation avoided}} $$

## Diagram

```text
Vendor claim: score 0.7 = 70% useful (vendor judgements, vendor ECE)
        |
        v
Local golden set: answerable + unanswerable + judged negatives
        |
        v
Reliability bins per slice: claimed vs observed useful-rate
   |-- calibrated locally --> threshold in probability space
   |-- miscalibrated -------> Platt/isotonic recalibration, re-bin
   |-- rank-only ------------> keep Top-K + sufficiency gate
        |
        v
Policy by risk tier: fail-open copilot vs fail-closed regulated
        |
        v
Versioned config + drift alarms + shadow re-validation on upgrade
```

## Worked example

Hypothetical worked example (illustrative numbers only): 1,200 judged pairs from your copilot golden set, binned by vendor score. Bucket 0.7–0.8: 200 pairs, 96 useful — observed 48% against a claimed ~75%. Bucket 0.8–0.9: 250 pairs, 190 useful — 76% against ~85%. Bucket 0.9–1.0: 300 pairs, 282 useful — 94% against ~95%. The vendor score is well calibrated at the top and badly over-confident in the 0.7 band on your corpus; slicing shows the short-keyword query type drives the gap (0.7–0.8 bucket only 35% useful there). Adopting the vendor's suggested 0.7 gate as-is would answer on evidence that is useful less than half the time in that band. Instead: Platt recalibration on a held-out split maps vendor 0.75 to local probability ≈ 0.50 and vendor 0.85 to ≈ 0.74; the copilot (fail-open tier, human fallback) sets its answer gate at local 0.55 with cited answers and one-click escalation, while the regulated surface sharing the stack gates at local 0.80 and abstains into a staffed queue. Launch metrics: empty-on-answerable, false-abstention rate, abstention precision on unanswerable queries, each per slice, with drift alarms on abstention rate. The vendor claim was not false — it was measured somewhere else. Your policy now rests on your numbers.

## Alternates

- **Adopt after validation, threshold at vendor 0.7:** legitimate only if local bins confirm calibration per slice with adequate sample sizes.
- **Hybrid gate:** calibrated score plus LLM sufficiency check, either can veto; higher abstention precision, extra latency and cost.
- **Reject probability framing:** keep rank-based Top-K retention and sufficiency abstention; use vendor score for ordering only.

## Traps

- Treating vendor ECE as a guarantee on your distribution, or 0.7 as a universal constant across corpora and versions.
- Validating on answerable-only data with no true negatives or unanswerable queries.
- Reporting bin point estimates from tiny samples as certification.
- Setting one threshold for all surfaces regardless of wrong-answer cost and fallback staffing.
- No contractual protection against silent model-version changes redefining the score scale.
- Forgetting the empty-result experience: abstention without clarification, escalation, or logging.

## Follow-ups

- The vendor ships a new version mid-contract with better ranking but shifted scores: walk the re-validation and rollout.
- Calibration holds in aggregate but fails for one language slice at 8% of volume: policy options and their fairness implications?
- Finance asks why you abstain on questions the old system answered: present the false-abstention vs wrong-answer economics.
- How large must each reliability bin be before you would sign off on a 0.7 gate for a regulated surface?
- The sufficiency-LLM gate and calibrated score disagree on 6% of queries: which wins, per tier, and how do you learn from the disagreement?

## Rubric (/100)

- Claim provenance interrogated; calibration as distribution property (20)
- Local reliability-bin validation design, slices, sample-size honesty (30)
- Recalibration path and rank-only fallback (15)
- Answer/abstain economics by risk tier, empty-result UX (20)
- Contractual version protection and operational drift/rollback plan (15)

## Closing

A calibrated score is a promise about a distribution. Verify the promise on yours, in bins, per slice, with negatives included — then threshold in local probability space, price the abstention, and pin the version. Until then, 0.7 is a ranking score wearing a probability costume.

## Sources

- Primary (vendor claim): Cohere Rerank 5 — calibrated relevance scores, "0.7 means 70% chance useful", vendor-measured ECE ≈ 0.058/0.057. https://cohere.com/blog/rerank-5 and https://docs.cohere.com/docs/rerank
- Primary: Cohere reranking best practices — pre-v5 scores normalised, query-dependent, not probabilities; borderline-pair threshold recipe. https://docs.cohere.com/docs/reranking-best-practices
- Primary: Sentence Transformers and BAAI docs — raw-logit score semantics for open cross-encoders, sigmoid preserves ranking. https://www.sbert.net/docs/cross_encoder/pretrained_models.html and https://huggingface.co/BAAI/bge-reranker-v2-m3/blob/main/README.md
- Primary: scikit-learn calibration guide — reliability diagrams, Platt, isotonic. https://scikit-learn.org/1.7/modules/calibration.html
- Seed trigger: Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4 — fixed threshold deleted top-ranked correct document; Top-K plus sufficiency fix. Author claims unverified.
- Creator corroboration, author claims unverified: Ashwin Sharan on bucketing your own labelled eval before trusting calibrated scores, https://www.linkedin.com/posts/ashwin-sharan_rag-informationretrieval-llm-activity-7518914894662930432-PGzi ; Pouya Ataei on ranking vs thresholding, https://www.linkedin.com/posts/pouya-ataei-ph-d-bb1254ba_ive-spent-a-lot-of-time-lately-tweaking-activity-7412399003973074946-62DG
- Cross-site companions: AI PM lesson https://atharvagondkar.github.io/ai-pm-syllabus/0522-empty-retrieval-as-a-product-failure-separating-context-retention-from-the-answer-decision-empty-on-answerable.html ; AI Engineering lesson https://atharvagondkar.github.io/ai-engineering-syllabus/0553-cross-encoder-score-semantics-and-threshold-calibration-raw-logits-sigmoid-vendor-calibrated-scores.html
