---
title: 'Your chunking benchmark fixed top-2 for every strategy: redesign it as an equal-budget comparison that can actually rank chunkers'
group: AI Engineering
order: 317
---
# Your chunking benchmark fixed top-2 for every strategy: redesign it as an equal-budget comparison that can actually rank chunkers

> Category: RAG evaluation / chunking benchmark design · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the motivating setup is a public experiment-in-progress post (Jisan Jamal, 2026-12-28, 7 chunking strategies on an HR policy, top-2 cosine) with **no results yet** — this question redesigns its proposed benchmark, it does not report its outcome. Numbers from other LinkedIn benchmarks are author claims with sample sizes attached; primary sources are Chroma, NVIDIA, Anthropic, LangChain, and the peer-reviewed NAACL 2025 semantic-chunking study. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

A team is comparing 7 chunking strategies — fixed, recursive, token/word, markdown-header, parent-child, contextual enrichment, semantic — on an HR-policy RAG system. Their harness retrieves top-2 chunks by cosine similarity for every strategy and scores the answers. Explain why this design cannot rank the strategies fairly, and redesign the benchmark: comparability conditions, metrics, document-type coverage, ablations, and the reproducibility manifest you would require before trusting its leaderboard.

## Angle

fixed k is not equal evidence: equalise the context-token budget, score retrieved tokens against gold spans, and report per document type — otherwise the benchmark measures chunk size, not boundary quality

## Model solution — key points

- Name the core unfairness precisely. Chunk sizes differ by an order of magnitude across arms: recursive chunks around 512 tokens, semantic fragments that can average ~43 tokens (author-claimed in a comparable 7-strategy benchmark), parent-child returning whole sections. Top-2 therefore delivers ~1,024 tokens of evidence to one arm, ~86 tokens to another, and several thousand to a third. The leaderboard ranks evidence volume and chunk size, not where boundaries were drawn. Any conclusion — "semantic loses", "parent-child wins" — is an artefact of the harness until budgets are equalised.
- Equalise the budget, report the implied k. Fix a context budget B (say 2,000 tokens, matching the generator's real context allocation) and fill it per strategy from the ranked list under a stated stop/truncate rule. Report how many chunks each arm needed: ~5 recursive versus ~46 semantic fragments is itself a finding about assembly cost, duplicate crowding, and ordering loss. Keep fixed-k as a secondary diagnostic view, never the headline. Also fix everything else: same corpus snapshot, parser, embedding model, index, distance metric, reranker and threshold, generator, prompt, and temperature across arms.
- Score tokens against gold spans, not documents. Build the question set with exact relevant spans labelled, following Chroma's token-level design, and report token precision, recall, and IoU of the retrieved union against the gold span. Document- or page-level relevance cannot see chunking: retrieving the right page with the rule but without its "after 6 months" qualifier counts as a hit and answers wrong. Span labels are what make boundary quality measurable.
- Keep retrieval and answer metrics separate, because they crown different winners. Retrieval: token IoU/precision/recall, Recall@k, MRR. Answer: correctness against reference, faithfulness, abstention correctness on unanswerable questions. Author-claimed evidence shows the split repeatedly — character chunking beating semantic on Recall@5 while losing MRR; parent-document lowest on context relevance (the metric penalises extra parent context) yet highest on answer similarity. Pre-register which family gates the shipping decision (answer correctness per critical slice) and which is diagnostic.
- Report a document-type matrix, not a pooled average. Rows: policy/manual, contract, FAQ, technical documentation, filings, academic PDFs. The seed's own next step — benchmark by document type — is correct, and primary evidence backs it: NVIDIA's five-dataset study found page-level best on average but per-dataset optima differed even within financial documents; an author-claimed filings benchmark had section-aware chunking collapse (NDCG 0.36 vs recursive 0.80) on a mixed 10-K/10-Q corpus while structure-aware methods win on clean homogeneous documents. Ship per-type winners if the matrix says so; a single global chunker is a convenience, not a finding.
- Ablate the neighbours separately. Reranking, similarity thresholds, query transforms, and contextual enrichment each move results independently — Anthropic's ablation attributes retrieval-failure reduction step by step (5.7% baseline to 3.7% contextual embeddings, 2.9% with contextual BM25, 1.9% with reranking, on their corpora). Design the benchmark so chunking is the only moving part in the headline comparison, then ablate rerank/threshold/enrichment as separate factors. Include cost in every arm: indexing compute (sentence embeddings for semantic, per-chunk LLM calls for contextual), index size, latency — NAACL 2025's verdict on semantic chunking is fundamentally a cost-effectiveness verdict.
- Require a reproducibility manifest and honest n. Corpus hash and type counts; parser and splitter class with every parameter (size, overlap, separators, semantic threshold rule and value, buffer); embedding model; budget rule; question-set version and gold-span provenance; per-arm chunk count and size distribution; latency and indexing cost. Attach n to every number and treat 20–30-question benchmarks — common in shared posts — as hypothesis generators. Stratify questions by type (factoid, exception/eligibility, multi-hop, table/numeric, unanswerable) with enough per slice to detect the regression you fear, and keep a fixed panel of previously failing questions as a regression set.

$$ \text{IoU} = \frac{|R \cap G|}{|R \cup G|} \qquad \text{fixed top-2: } 2 \times 512 \approx 1024 \text{ tok} \quad\text{vs}\quad 2 \times 43 \approx 86 \text{ tok} $$

$$ \text{equal budget: } \sum_{i=1}^{k_s} |c_i| \le B \ \forall s, \quad k_s \text{ is a reported result, not a constant} $$

## Diagram

```text
Broken harness:  top-2 for all arms
  recursive 2x512=1024 tok | semantic 2x43=86 tok | parent 2 sections
  -> leaderboard ranks evidence volume, not boundaries

Redesigned harness:
  same corpus/questions/gold spans/embeddings/reranker/generator
                              |
  7 arms fill equal budget B=2000 tok, implied k reported per arm
                              |
  token precision/recall/IoU  +  answer correctness/faithfulness/abstention
                              |
  document-type matrix (policy | contract | FAQ | filings | PDFs)
  ablations: rerank, threshold, enrichment as separate factors
  manifest: params, size distribution, cost, n attached to every cell
```

## Worked example

Hypothetical worked example (illustrative numbers only): under the original top-2 harness, recursive scores 78% answer correctness, semantic 61%, parent-child 84% — and the team concludes parent-child is the winner. Under equal 2,000-token budgets with gold-span scoring, suppose recursive reaches 81% (4 chunks, token recall 0.94), semantic 74% (44 fragments, token recall 0.88, qualifier fragments crowding out), parent-child 82% (token recall 0.96 but precision 0.07 and 1.8x latency), and markdown-header with heading metadata 83% on the policy slice but 58% on inconsistently headed legacy documents. The redesigned benchmark changes the decision three ways: parent-child's margin shrinks to noise once its evidence-volume advantage is removed; heading-metadata structure splitting wins the actual policy corpus; and the legacy-document cell warns that the winner is per-type, not global. None of that is visible at fixed top-2. The numbers are invented; the confound is not — it is arithmetic.

## Alternates

- **Keep top-2 but normalise chunk sizes first (force every arm to ~512 tokens)** — Wins as a quick boundary-quality probe at one operating point; loses the real question, because chunk size is part of each strategy's identity — semantic fragmentation and parent expansion are the phenomena under test, and normalising them away benchmarks a system nobody would ship.

- **Skip retrieval metrics, judge answers only with an LLM judge** — Wins on simplicity and end-to-end relevance; loses diagnosability (retrieval failure vs generation failure indistinguishable), inherits judge bias, and cannot detect evidence-completeness regressions that answers happen to mask. Pair answer scoring with token-level retrieval scoring instead.

## Traps

- Fixed k across arms with different chunk sizes — the headline trap; evidence volume masquerades as strategy quality.
- Gold labels at document/page level, making chunking invisible and inflating recall when the index unit is smaller than the label unit.
- Pooling document types into one average and shipping the pooled winner to the slice where it collapses.
- Changing reranker, threshold, or embedding alongside the chunker and attributing the whole delta to chunking.
- Quoting small-n or anecdotal percentages (20–30 questions, or no eval size at all) as established rankings; and misattributing published numbers, such as assigning Chroma's 91.9% LLM-chunker recall to semantic chunking.
- No manifest: threshold rule, overlap, parser version, and chunk-size distribution unrecorded, so the leaderboard cannot be reproduced after the next re-index.

## Follow-ups

**1. Why not just raise k for small-chunk arms until token counts match on average?** That is equal budget done sloppily: mean chunk size hides distribution, and per-question fill matters — a question whose fragments are tiny needs more slots than the average implies. Fill to a per-question budget and report implied k distribution.

**2. How big should the question set be?** Sized per slice, not in total: enough exception/eligibility and multi-hop questions to detect the regressions chunking actually causes. Dozens per critical type with gold spans beats hundreds of unlabelled factoids; grow it from production failures.

**3. Parent-child wins answer correctness but loses token precision — ship it?** If the pre-registered gate is answer correctness per critical slice and latency/cost budgets hold, yes — precision is diagnostic. But check the equal-budget margin first; much of parent-child's fixed-k advantage is evidence volume.

**4. Where does contextual enrichment fit — arm or ablation?** Both: an arm in the headline matrix with indexing cost in the manifest, and an ablation factor to separate its effect from boundary choice. Anthropic's step-wise attribution is the template.

**5. The matrix says different winners per document type. One chunker or many?** Route by document type at ingestion if the margin is material and type detection is reliable; the manifest and per-type regression panel keep the added complexity honest. A single chunker chosen for operational simplicity should be a stated trade-off, not a benchmark claim.

**6. What would make you distrust this benchmark's own leaderboard?** Gold spans labelled by the same model family being evaluated without human spot-checks, question leakage into chunking parameter tuning, or a corpus snapshot that excludes the messy legacy documents production actually serves.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Diagnosis / framing | 20 | Names fixed-k evidence-volume confound with arithmetic, not generic "unfair" |
| System / evaluation design | 30 | Equal budget + implied k, gold spans, token IoU, frozen neighbours |
| Metrics and gates | 20 | Retrieval vs answer families separated; per-type matrix; pre-registered gate |
| Failure modes and traps | 15 | Label granularity, pooling, attribution, small-n, misattributed numbers |
| Trade-offs and rollout | 15 | Cost per arm, per-type routing, manifest, regression panel |

## Closing

I would not trust any ranking from a fixed top-2 harness, because top-2 hands recursive chunking roughly a thousand tokens of evidence, semantic fragments under a hundred, and parent-child whole sections — it ranks chunk size, not boundaries. The redesign freezes corpus, embeddings, reranker, and generator; fills an equal context-token budget per arm and reports the implied k; scores retrieved tokens against gold spans with precision, recall, and IoU alongside answer correctness and abstention; reports a document-type matrix instead of a pooled average; ablates reranking, thresholds, and enrichment separately with cost attached; and publishes a reproducibility manifest with n on every cell. That is the benchmark whose leaderboard can actually choose a chunker — and it will probably choose different chunkers for different document types, which is a finding, not a failure.

## Sources

- Jisan Jamal, 2026-12-28, https://lnkd.in/p/d7hghCBd — seed experiment in progress, 7 strategies, top-2 cosine, **no results yet**; benchmark by document type is its stated next step.
- Primary: Chroma, Evaluating Chunking Strategies for Retrieval, https://trychroma.com/research/evaluating-chunking — token-level precision/recall/IoU against exact excerpts.
- Primary: NVIDIA, Finding the Best Chunking Strategy for Accurate AI Responses, https://developer.nvidia.com/blog/finding-the-best-chunking-strategy-for-accurate-ai-responses/ — chunking isolated in a fixed pipeline; per-dataset optima differed.
- Primary: Anthropic, Contextual Retrieval, https://www.anthropic.com/engineering/contextual-retrieval — step-wise ablation template and enrichment cost.
- Primary: LangChain, Chunk documents for retrieval, https://docs.langchain.com/oss/python/langchain/chunking — recursive default, header metadata, semantic experimental.
- Primary (peer-reviewed): Qu, Tu & Bao, Findings of NAACL 2025, https://aclanthology.org/2025.findings-naacl.114/ — semantic chunking cost-effectiveness.
- Creator evidence, author claims unverified: Giulio Cornelio Grossi, equal ~2,000-token budget, semantic ~43-token chunks, n=30 synthetic, https://www.linkedin.com/posts/giulio-cornelio-grossi_rag-aiengineering-llm-activity-7526237516056715264-VtFT ; faridhassani95 (slug-derived handle), MRR vs Recall@5 disagreement, https://www.linkedin.com/posts/faridhassani95_llm-rag-llmengineering-activity-7492489343832461312-b-FO ; Karthikeya Gangisetty, context relevance vs answer similarity split, https://www.linkedin.com/posts/karthikeya-gangisetty_rag-aiengineering-llm-activity-7444594294751084544-bs_G ; Devansh Bhatt, section-aware collapse on mixed filings, https://www.linkedin.com/posts/devanshbhatt26_github-dbhatt90financebench-rag-lab-activity-7450135857694531584-3aj2
