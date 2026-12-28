---
title: RAG chatbot giving wrong answers
group: AI Engineering
order: 45
---
# RAG chatbot giving wrong answers

> Category: RAG debugging · Difficulty: hard · Company: Mistral AI · Status: single report · Sourcename: DEV / LLM Dojo — what OpenAI, Anthropic, Mistral and Meta ask

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your RAG chatbot keeps giving wrong answers. How do you find out why, and fix it systematically?

## Solution

### Points

- Build a labelled failure set from real wrong answers; classify: not retrieved, retrieved wrong, retrieved right but answer wrong, stale source.
- Retrieval metrics: recall@k on golden questions; check chunking, embedding model mismatch, filters, hybrid BM25+vector, reranking.
- Generation: faithfulness grading, citation requirement, abstention threshold, prompt/context ordering.
- Fix in order of failure share; add regression eval so fixes don't break other slices.

### Structure

- Pin the constraints first: scale, latency budget, cost ceiling, correctness bar — the crux here is split retrieval failure from generation failure.
- Sketch the data/control flow end to end before optimising any single box; label where state lives.
- Do the arithmetic out loud: tokens, bytes, FLOPs, bandwidth, or QPS — whichever binds — with units.
- Handle failure modes: retries, idempotency, partial failure, backpressure, and what degrades gracefully.
- Evals/observability: how you prove it works (golden set, traces, metrics) and catch regressions in CI/prod.
- Trade-offs and next bottleneck: what you deliberately did not build, and what breaks first at 10× scale.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Wrong answers from production -> labelled failure set
        |
        v
Classify each failure:
  not retrieved | retrieved wrong |
  retrieved right, answer wrong | stale source
        |
        v
Retrieval: recall@k, chunking, embedding match,
  filters, hybrid BM25+vector, reranking
Generation: faithfulness, citations, abstention
        |
        v
Fix by failure share -> regression eval per slice
```

## Deep dive — derivations, edge cases and decision rules

Attribute before fixing, because end-to-end accuracy factorises. A correct grounded answer needs the right evidence retrieved and then used faithfully, so roughly $P(\text{correct}) \approx P(\text{evidence in context}) \cdot P(\text{faithful} \mid \text{evidence})$, plus a small term for answers the model knows without retrieval. This factorisation gives you an oracle experiment for each factor: feed the golden chunk directly and measure generation accuracy — if it stays low, no retriever improvement will save you; conversely, measure recall@$k$ of golden chunks to bound what generation could ever achieve. The failure taxonomy then maps to fixes with different costs. Not-retrieved failures implicate chunking (evidence split across boundaries), embedding mismatch (query and document phrasing far apart, where hybrid BM25 catches exact identifiers vectors miss), or filters silently excluding the source. Retrieved-but-buried failures implicate ranking: evidence at position 9 of 10 suffers the lost-in-the-middle effect, so reranking and smaller $k$ with better precision often beat larger $k$. Retrieved-and-used-wrongly implicates generation: the model blends prior knowledge over the chunk, misreads a table, or answers a neighbouring question. Stale-source failures implicate the pipeline, not the model at all. Quantify each class on a labelled failure set sampled from real wrong answers — proportions, not anecdotes — because fixing a 5% class while a 50% class stands is the standard way teams burn a quarter. Sample size matters: estimating a failure share to within $\pm5$ points at 95% confidence needs roughly $n\approx1.96^2\cdot0.25/0.05^2\approx384$ labelled failures worst-case.

$$
P(\text{correct}) \approx \underbrace{P(\text{evidence retrieved})}_{\text{recall@}k}\cdot \underbrace{P(\text{faithful}\mid\text{evidence})}_{\text{oracle-chunk test}}
$$

**Hypothetical sensitivity example.** Suppose, hypothetically, 400 labelled failures split as: 45% evidence not in top-10, 20% evidence present but ranked below position 5, 25% evidence top-5 yet answer wrong, 10% stale source. End-to-end accuracy is 60%. A reranker that promotes buried evidence could recover much of the 20% class; if it fixes half, accuracy rises about $0.4\cdot0.10=4$ points. Doubling $k$ from 5 to 10 attacks the 45% class only if recall@10 materially exceeds recall@5 — say recall rises 0.78 to 0.84 — but the extra context may depress faithfulness from 0.85 to 0.80, giving $0.84\cdot0.80=0.672$ versus $0.78\cdot0.85=0.663$: a wash, and the crossover is exactly where faithfulness loss eats recall gain. Fixing chunking to lift recall@5 itself to 0.86 at unchanged faithfulness yields $0.86\cdot0.85\approx0.73$, the biggest lever, matching its 45% failure share. The numbers are invented; the discipline — multiply the factors before funding a fix — is the point.

Probes: "Just use a bigger model?" — test it on the oracle-chunk set; if faithfulness is already 0.95 there, the bigger model buys little and retrieval is the wall. "Users say answers got worse after the embedding upgrade" — slice by query type; identifier-heavy queries often regress under pure vector search, arguing for hybrid retrieval. "The chunk contains the answer but also a contradictory older paragraph" — that is a corpus hygiene and versioning problem surfacing as generation error. "How do you stop it answering from memory?" — require citations, verify entailment, and abstain below an evidence threshold; measure abstention correctness separately so the system does not game accuracy by refusing everything.

Decision rules: if oracle-chunk accuracy is low, then fix generation, prompting or the model before touching retrieval. If recall@$k$ is the binding factor, then fix chunking, hybrid search and filters before reranking cosmetics. If raising $k$ does not raise the product of recall and faithfulness on the golden set, then keep $k$ small. If a failure class is under roughly 10% of labelled failures, then defer it regardless of how interesting it is. If a fix ships, then the regression set must include the other classes, because retrieval and generation fixes routinely trade places.

Keep a small set of questions whose answers changed recently as a canary slice: they detect stale-index and version-ranking failures that static golden sets, built from stable documents, systematically miss. Freshness failures otherwise hide inside the generation-error bucket and send the team debugging the wrong component.

### Sources

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)

## Rubric

- **Correctness of core mechanism/maths** — 30 pts
- **System design under stated constraints** — 25 pts
- **Failure modes, idempotency, backpressure** — 15 pts
- **Evals, observability, regression safety** — 15 pts
- **Cost/latency trade-offs** — 10 pts
- **Clarity of explanation** — 5 pts

## Angle

split retrieval failure from generation failure

## Follow Up Chain

- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around split retrieval failure from generation failure: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.
- **How does this change if the model gets 10× better — or 10× more expensive — next quarter?** — Revisit: Build a labelled failure set from real wrong answers; classify: not retrieved, retrieved wrong, retrieved right but answer wrong, stale source. Separate durable product value (workflow, data, distribution) from model capability you rent.
- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to split retrieval failure from generation failure; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Retrieval metrics: recall@k on golden questions; check chunking, embedding model mismatch, filters, hybrid BM25+vector, reranking. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.

## Alternate Answers

#### Title

Simpler deterministic/heuristic baseline first

#### When

Wins when it meets the quality bar at a fraction of cost/latency and gives you the eval harness to prove an LLM version is actually better on split retrieval failure from generation failure.
#### Title

Buy/managed service instead of self-hosting

#### When

Wins when volume is uncertain or team is small (no GPU ops, faster launch); self-host wins at sustained high volume, strict data residency, or custom kernels/batching needs.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “RAG chatbot giving wrong answers”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is split retrieval failure from generation failure. I would start by build a labelled failure set from real wrong answers; classify: not retrieved, retrieved wrong, retrieved right but answer wrong, stale source. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
