---
title: 'You halved chunk size and Recall@k went up, but answer quality went down: diagnose and design the chunking evaluation'
group: AI Engineering
order: 313
---

# You halved chunk size and Recall@k went up, but answer quality went down: diagnose and design the chunking evaluation

> Category: Chunking evaluation / retrieval metrics · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: the RAG triad originates with TruLens and all three legs are reference-free and typically LLM-judged, so grounded is not true, relevant is not complete, and high context relevance hides the context-recall blind spot — the recall blind spot. Thresholds and chunk-size defaults in LinkedIn posts are author claims, not norms. Citations are not groundedness: presence, validity, support and groundedness are four different measurements. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your team halved chunk size in a RAG system. Recall@k on the retrieval test set went up, yet answer quality ratings and task success went down. Diagnose what happened and design the chunking evaluation that would have caught it before shipping.

## Angle

retrieval-only recall rewards tiny chunks that fragment evidence: evaluate chunking end-to-end on answer correctness, faithfulness and context recall jointly, because the metric you optimise is the system you get

## Model solution — key points

- Diagnose the metric first: Recall@k asks whether a labelled relevant chunk appears in the top k. Halving chunk size mechanically helps it — more, smaller chunks mean the labelled passage is likelier to match a query tightly, near-duplicate fragments crowd the top k, and if labels were defined at document or passage level, smaller units game the denominator. None of that says the assembled context still contains complete, usable evidence. Retrieval-only recall is a proxy; the team optimised the proxy and shipped the regression. This is the tiny-chunk trap: precision-looking retrieval, fragmented generation.

- Name the fragmentation mechanisms. Halved chunks split claims from their conditions: the eligibility rule lands in one chunk, its exception in the next; a table row separates from its header; a procedure loses step ordering; pronouns and defined terms lose antecedents. The generator then answers from partial evidence — grounded in what it saw, wrong about the whole — or stitches fragments from different documents into a fluent composite. Context relevance per chunk can even rise while answer correctness falls, because every fragment is on-topic and none is sufficient. Overlap, heading inheritance, and parent-child expansion exist precisely to buy back the context that small chunks strip.

- Check the confounders before concluding. Did k stay fixed while chunk size halved, so total context tokens halved too — less evidence per answer by construction? Did reranking depth, score thresholds, or deduplication change with the re-index? Are near-duplicate fragments from one document filling slots that used to hold diverse sources, collapsing source diversity? Did the retrieval test set labels survive re-chunking, or were gold chunks re-derived in a way that flatters small units? A disciplined diagnosis replays the same golden questions through old and new indexes with token budget, k, and reranker held constant in turn, and reads failing answers against their assembled contexts.

- Design the evaluation that catches this: chunking is an end-to-end decision, so score it end-to-end. Golden set of real questions with reference answers and expected sources, stratified by question type — factoid, exception/eligibility, multi-hop, table/numeric, unanswerable. For each candidate chunking (size, overlap, structure-awareness, parent-child, contextual prefixes), measure jointly: context recall (reference claims attributable to retrieved context), context precision, faithfulness, answer correctness against reference, citation support, and abstention correctness — plus latency and cost per answer. Retrieval metrics (Recall@k, MRR, nDCG) stay as diagnostics, never as the ship gate.

- Sweep, do not guess, and sweep on your corpus. Chunk-size defaults quoted in posts — 256 to 512 tokens, 10 to 20 percent overlap — are author claims, not norms; the transferable method is a sweep on your own documents and questions. Vary one factor at a time around the incumbent: size, overlap, boundary strategy (fixed, recursive, semantic, structure-aware with header/table/code units), and context restoration (parent expansion, chunk-specific contextual prefixes before embedding, as in Anthropic's contextual retrieval, which cut top-20 retrieval failure on their corpora — their numbers, your method). Keep the embedding model, index, reranker and prompt frozen during the sweep, or attribute nothing.

- Read slices and worst cases, not just means. The regression hid in exception and multi-hop questions while factoid questions improved; aggregate answer quality moved less than the slice that mattered. Report per-type correctness and recall, worst-decile questions, and a fixed panel of previously failing questions as a regression set. Inspect assembled contexts for the failures: was the evidence absent (recall), present but fragmented (chunking), present but buried (ranking/assembly), or present and ignored (generation)? Each answer points at a different fix, and chunk size is only one of them.

- Ship behind a gate with a rollback. Pre-register the bar: candidate chunking must not regress answer correctness or context recall on any critical slice, must hold faithfulness and citation support, and must justify its re-indexing cost — re-embedding the corpus, dual-index migration, and cache invalidation are part of the change price. Roll out on sampled traffic with reference-free groundedness and relevance monitoring plus human-rated answer quality, compare against the incumbent index, and keep the old index until the new one earns cutover. Chunking changes are index-schema changes; treat them with migration discipline, not config-flag casualness.

$$ \text{context recall} = \frac{\text{reference claims attributable to retrieved context}}{\text{all reference claims}} \qquad \text{Recall@k} \uparrow \nRightarrow \text{correctness} \uparrow $$

## Diagram

```text
chunk size halved ──► Recall@k up (tiny fragments match tightly, duplicates crowd top k)
                  └─► evidence fragmented: rule | exception, row | header, step order lost
                      └─► answer correctness down, faithfulness flat/up (partial evidence)
evaluation that catches it:
golden set (stratified) ──► context recall + precision + faithfulness
                         + answer correctness + citation support + abstention
                         sliced by question type; Recall@k = diagnostic only
```

## Worked example

Hypothetical worked example (illustrative numbers only): halving chunks from a hypothetical 800 to 400 tokens lifts Recall@5 from 0.81 to 0.87 on the retrieval set, while golden-set answer correctness falls from 0.84 to 0.76 and exception-question correctness from 0.78 to 0.61; context recall is flat at 0.79 because fragments retrieve the rule without its exception, and faithfulness rises slightly since answers stick to partial evidence. Diagnosis replay shows near-duplicate fragments filling three of five slots. The fix that wins the sweep is hypothetical structure-aware chunking at the original size with heading inheritance and parent-child expansion: Recall@5 0.85, correctness 0.87, exception slice 0.82. Numbers invented; the transferable design is joint end-to-end scoring — context recall, correctness, faithfulness, citation support, abstention — sliced by question type, with retrieval recall demoted to diagnostic. Chunk-size defaults from posts are author claims, not norms.

## Alternates

- **Keep halved chunks, just raise k to restore context tokens** — Wins if fragmentation was really a token-budget artefact and fragments reassemble cleanly in rank order; loses when exceptions, headers and ordering were destroyed at boundaries — more fragments of broken evidence is still broken, at higher latency and cost.

- **Revert to the old chunking and stop experimenting** — Wins as immediate rollback to stop user harm; loses as strategy, because the incumbent was never end-to-end evaluated either — structure-aware or parent-child chunking may beat both, and only the sweep can say.

## Traps

- Shipping on Recall@k alone: retrieval-only recall rewards tiny, tightly matching fragments and cannot see fragmented evidence or wrong answers.

- Holding k fixed while halving chunk size and calling it a chunking test, when total context tokens also halved — two variables changed, nothing attributed.

- Quoting 256-512 token or 10-20 percent overlap defaults from posts as norms instead of sweeping on your own corpus and questions; author claims are not evidence.

- Reading aggregate means while the exception/multi-hop slice collapses; the regression that matters is usually slice-shaped.

- Re-chunking without migration discipline: no dual index, no rollback, no accounting for re-embedding cost and stale citations to old span IDs.

## Follow-ups

**1. Why can faithfulness rise while answer quality falls?** Faithfulness checks claims against retrieved context; fragmented context grounds partial answers perfectly. Grounded is not true and relevant is not complete — pair faithfulness with context recall and correctness against references.

**2. Small chunks for retrieval, large for generation — is parent-child the answer?** Often: retrieve precise child chunks, expand to parent sections for generation, restoring conditions and headers. Price it: more context tokens, assembly complexity, and it must win the same end-to-end sweep, not win by fashion.

**3. How big should the golden set be?** Big enough per slice to detect the regression you fear: dozens of questions per critical type beats hundreds of undifferentiated ones. Grow it from production failures and corrections; a small, stratified, maintained set beats a large stale one.

**4. Contextual prefixes before embedding — worth it?** Anthropic's contextual retrieval shows chunk-specific context plus hybrid retrieval and reranking cutting retrieval failure substantially on their corpora. It costs an indexing-time model call per chunk; adopt it if your sweep shows recall and correctness gains that pay for re-indexing.

**5. Recall@k went up, so retrieval improved — defend or refute?** Refute as stated: the labelled unit changed when chunks halved, near-duplicates crowd top k, and the metric never asked whether assembled evidence was complete. Re-measure with context recall against reference answers at fixed token budget.

**6. What do you monitor after shipping a chunking change?** Sampled groundedness and answer relevance for drift, human-rated correctness on a rotating sample, abstention and user-correction rates, per-slice dashboards, and the regression panel of previously failing questions on every index change.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---:|---|
| Diagnosis / framing | 20 | Names the real mechanism (support vs presence; proxy-metric fragmentation), not symptoms |
| System / evaluation design | 30 | Claim-span binding, calibrated verification, tiered policy — or joint end-to-end golden-set scoring, sliced |
| Metrics and gates | 20 | Precision/completeness/unsupported rate, or recall/correctness/faithfulness jointly; bars priced, not copied |
| Failure modes and traps | 15 | Contradiction, abstention, judge capture — or confounders, slice collapse, migration discipline |
| Trade-offs and rollout | 15 | Latency/cost tiering, shadow mode, rollback; honest residual-risk statement |


## Closing

I would diagnose the metric before the system. Recall@k rewards small, tightly matching fragments, so halving chunk size can lift retrieval scores while splitting rules from their exceptions, rows from headers, and steps from their ordering — every fragment on-topic, none sufficient, answers grounded in partial evidence and wrong about the whole. The evaluation that catches this treats chunking as an end-to-end decision: a stratified golden set with reference answers, scored jointly on context recall, context precision, faithfulness, answer correctness, citation support and abstention, sliced by question type, with retrieval recall demoted to diagnostic. Sweep size, overlap, boundary strategy and context restoration on your own corpus with everything else frozen, pre-register slice-level bars, and ship behind a dual-index gate with rollback. Defaults from posts are author claims; your sweep is the evidence.

## Sources

- Greg Coquillo, "How RAG actually works?", 2026-12-28, https://lnkd.in/p/dh96eY7z — seed explainer; 8 steps plus triad, triad unattributed in the post, image contents not text-verifiable and not taught from here.
- Primary: TruLens RAG Triad documentation, https://www.trulens.org/getting_started/core_concepts/rag_triad/ — origin of the triad; claim-decomposition groundedness; reference-free limits.
- Primary: RAGAS metrics documentation, https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/ and https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/ — faithfulness, context precision, context recall.
- Primary: Anthropic, Contextual Retrieval, https://www.anthropic.com/engineering/contextual-retrieval — contextual chunk prefixes, hybrid retrieval, reranking; recall-at-20 failure metric on stated corpora.
- Primary: Anthropic Citations documentation, https://platform.claude.com/docs/en/build-with-claude/citations — cited text guaranteed real; entailment not guaranteed. Citations are not groundedness.
- Creator evidence, author claims unverified: Praveen Kasthana (slug-derived), https://www.linkedin.com/posts/praveenkasthana_why-citations-alone-dont-solve-hallucination-activity-7430091676431450112-hNfe ; Nirav Vaghasiya on chunk-size sweeps, https://www.linkedin.com/posts/niravrvaghasiya_artificialintelligence-machinelearning-activity-7495351827136430082-GfXb . Thresholds and defaults in LinkedIn posts are author claims, not norms.

