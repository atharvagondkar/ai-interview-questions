---
title: 'Right at turn 1, wrong at turn 8: same index, same reranker — multi-turn history shrinkage eval'
group: System Design
order: 263
---
# Right at turn 1, wrong at turn 8: same index, same reranker — multi-turn history shrinkage eval

> Category: RAG serving / multi-turn evaluation · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

A RAG copilot answers a question correctly as the first message of a conversation, but the same question asked at turn 8 of a long conversation gets a wrong, uncited answer. The index, embedding model and reranker are unchanged, and your single-turn eval set is green. Design the diagnosis and the evaluation protocol that would have caught this before launch: how history growth shrinks the evidence budget, how you build realistic-history evals, what you slice by, and what serving-side budget arbitration prevents it. Include architecture, scaling, and deployment on AWS, GCP and Azure.

## Angle

history growth silently taxes the evidence budget, and single-turn evals cannot see it

## Model solution — key points

- Mechanism first: the window is a fixed budget — system + tools + history + evidence + question + output reserve. Raw transcript history grows every turn, so if evidence gets whatever is left, the chunk budget shrinks turn by turn. Same query, same index, same reranker: at turn 1 five chunks fit, at turn 8 two fit and the gold chunk is packed out. Nothing in retrieval changed; assembly starved. Secondary effects compound it: query rewriting drifts with long context, summarised history loses qualifiers, and lost-in-the-middle position of evidence shifts as history pushes it around.
- Diagnose from manifests, not vibes: per-turn assembly manifest (section token totals, included/dropped chunk IDs with rank and reason, policy version). Replay the turn-8 conversation with the turn-8 question as turn 1 (passes) and with history truncated/summarised at several lengths (find the turn where gold drops). Plot evidence-budget-by-turn and rank-1 drop rate by turn depth across production traffic; the signature is drop rate rising with turn index while recall@k is flat.
- Eval protocol — realistic-history replay: build eval conversations, not eval questions. Sources: anonymised production transcripts (consent/privacy permitting), synthetic multi-turn scripts generated from real task flows, and adversarial long-history cases (topic drift, corrections, negations). Each case: a scripted history of N turns, then a probe question with a known gold chunk and expected answer/citation. Run the identical probe at turn depths 1, 4, 8, 16 by padding with realistic history, so the only variable is history pressure.
- Slice everything by turn depth: answer correctness, citation presence, in-prompt recall, rank-1/2 drop rate, evidence tokens admitted, latency and cost per turn. Report the turn-depth curve, not an average — an average over mostly-short conversations hides the turn-8 cliff exactly as the single-turn set did. Launch gate example: correctness at turn 8 within X points of turn 1, rank-1 drop rate below Y at every depth, on a set refreshed from production history shapes monthly.
- Serving fix — budget arbitration with floors, not leftovers: per-section caps and floors (evidence floor that history cannot eat; history cap that triggers compaction; tool-schema budget via lazy loading), arbitrated by a versioned assembler service in the request path. History compaction ladder: verbatim last K turns + structured state (facts, decisions, open threads) + rolling summary of older turns, triggered by token thresholds, with the summary itself evaluated for qualifier loss. Query rewriting to standalone form before retrieval so retrieval quality does not depend on history length.
- Assembly as a serving stage: deterministic, unit-tested, versioned; emits a trace span with included/dropped IDs so any answer can be audited to its exact prompt. Token counting with the model's tokenizer, per-chunk counts cached at index time, rendered-prompt count pre-flight. Policy changes ship via shadow mode (assemble both ways, compare manifests and sampled answer quality) then A/B by conversation, never by turn, to avoid within-conversation contamination.
- Failure and abuse cases: a user pastes a huge document into history (cap per-turn tokens, summarise or reference-by-ID instead of inlining); history poisoning via earlier assistant errors being treated as fact (structured state distinguishes user facts from model claims); summary drift over 50 turns (periodic re-grounding, verbatim retention of numbers/dates/negations); privacy — history replay evals must be anonymised and access-controlled, manifests store chunk IDs not raw customer text where possible.
- Cost/latency: history is re-sent every turn, so cost grows quadratically-ish with conversation length under naive resend; prompt caching of the stable prefix (system + tools + early history) cuts input cost but any history rewrite invalidates the cache — compact rarely and in big steps, keep the prefix stable between compactions. Evidence floor also caps worst-case spend per turn, making unit economics predictable by turn depth.

## Diagram

```text
Retrieved + reranked (recall@k)
        |
        v
Context assembly: budget + packing policy
        |
        v
Rendered prompt (in-prompt recall) -> answer + citations
```

## Worked example

Hypothetical numbers, labelled as such: window 16,384; system+tools 2,400; output reserve 1,200; question ~150; so history+evidence share 12,634. Average turn adds ~900 tokens of transcript. Turn 1: history 0, evidence budget capped at 3,500 by policy, 6 chunks admitted, gold in-prompt, correct cited answer. Turn 8: history ~6,300, leftover evidence budget = 12,634-6,300 = 6,334 but the assembler's naive cap ordering lets history + tool results take 9,800 first, leaving ~2,800 minus headers; only 3 chunks fit and gold (rank 2, 950 tokens) is skip-dropped behind two smaller chunks — wrong answer, no citation. Eval replay of 400 probe questions at depths 1/4/8/16 (hypothetical): correctness 88% / 85% / 71% / 58%, rank-1 drop rate 0.3% / 0.9% / 4.6% / 9.8% — the cliff is invisible in the pooled 75.5% average and in the single-turn set's 88%. After evidence floor 3,200 + history compaction at 5,000 tokens: turn-8 correctness 84%, rank-1 drop 0.5%, cost per turn-8 request down ~18% from shorter resent history (hypothetical).

## Architecture

Client -> API gateway -> conversation service (session state, structured facts, compaction triggers) -> query rewriter (standalone query) -> retriever (hybrid dense+BM25, permission-filtered) -> reranker (cross-encoder, top 30 -> top 10) -> assembler service (versioned budget arbitration: section floors/caps, tokenizer-accurate packing, dedupe-before-budget, edge ordering last; emits assembly manifest + trace span) -> LLM gateway (model routing, prompt-cache-aware prefix, pre-flight token check) -> answer with citations. Side paths: manifest/event stream -> analytics (drop-by-rank x turn-depth dashboards, alerts); eval harness replays scripted histories against the same assembler version in shadow; compaction worker summarises older turns asynchronously and writes structured state. Stores: session store (history + state), vector index + document store (chunk text, cached token counts, ACLs), manifest lakehouse for audit/eval mining.

## Scaling

Stateless assembler and rewriter tiers scale horizontally; token counting is CPU-cheap with cached per-chunk counts. Bottlenecks: reranker GPU/CPU at peak QPS (batch, cache rerank results per query+chunk-set), LLM input tokens (history resend dominates cost — prompt caching, compaction, evidence caps), session-store hot keys for very long conversations (cap history, shard by conversation ID). Backpressure: degrade by tightening evidence cap and history verbatim window before shedding requests; never degrade by silently dropping rank-1 evidence. Multi-region: session affinity or replicated session state with read-your-writes for the active conversation; index replicated read-only per region.

## Deployment — AWS / GCP / Azure

- AWS: ECS/EKS for assembler/rewriter services, Bedrock or self-hosted models behind the LLM gateway, OpenSearch (hybrid) or pgvector on RDS/Aurora, DynamoDB session store, S3 + Athena for manifests, CloudWatch alarms on rank-1 drop rate by turn depth.
- GCP: Cloud Run/GKE services, Vertex AI models + Vector Search, Firestore/Cloud SQL sessions, BigQuery manifest analytics, Cloud Monitoring alerts on the same drop-by-rank x depth slices.
- Azure: AKS/Container Apps, Azure OpenAI + AI Search hybrid retrieval, Cosmos DB sessions, ADLS + Synapse/Fabric for manifests, Azure Monitor alerts; private endpoints/VNet for enterprise data residency.
- All clouds: IaC, assembler policy version pinned per deployment, shadow-then-A/B rollout by conversation, rollback = previous policy version, eval gate (turn-depth curve) in CI before promotion.

## Alternates

- **Structured state + short verbatim window (aggressive compaction).** Wins for long task-oriented copilot sessions where facts/decisions matter more than exact wording: predictable budget, lower cost. Loses for legal/medical verbatim needs and when state extraction errors compound.
- **Verbatim history with a large window and evidence floor only.** Wins when conversations are short-to-medium and fidelity matters: simplest, no summary loss. Loses on cost at scale and still cliffs eventually without compaction.

## Traps

- Averaging quality over all turns: mostly-short conversations dilute the turn-8 cliff into a green-looking mean.
- Padding eval history with lorem ipsum or repeated turns: unrealistic history does not reproduce rewriting drift, summary loss or budget pressure shape.
- Fixing by enlarging the window only: delays the cliff to turn 20, raises cost/latency, and still has no evidence floor or drop visibility.
- Summarising history aggressively without evaluating the summary: qualifiers, negations and numbers vanish and retrieval rewrites go wrong.
- A/B testing assembly policy per turn instead of per conversation: within-conversation contamination makes the comparison meaningless.

## Follow-ups

**1. How do you get realistic histories without violating privacy?**
Anonymised/redacted production transcripts under consent and retention policy, synthetic scripts from task flows validated against production length/topic distributions, and access-controlled eval storage; manifests keep chunk IDs and token counts, not raw text, where possible.

**2. History compaction vs bigger window vs evidence floor — order of investment?**
Evidence floor first (stops silent loss today, cheap), compaction second (cost + quality), window last (rented headroom, re-verify tokenizer/position behaviour per model).

**3. The probe passes at turn 8 with summarised history but fails with verbatim. What does that tell you?**
Budget starvation, not retrieval: summarisation freed evidence space. Confirm via manifest evidence tokens and gold in-prompt status in both runs.

**4. How do you eval the history summary itself?**
Qualifier/number/negation retention tests, downstream probe accuracy with summary vs verbatim at equal budget, and contradiction rate when later turns correct earlier facts.

**5. What alert fires before users notice turn-depth decay?**
Rank-1/2 drop rate and in-prompt recall sliced by turn depth, plus evidence-tokens-admitted p50 by depth; alert on depth-8+ slices, not the pooled rate.

**6. A single tenant's conversations are 5x longer than everyone else's. Design impact?**
Per-tenant budget/compaction policy, cost attribution by turn depth, hot-session handling, and eval slices per tenant segment so their cliff is not averaged away.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Mechanism + budget arbitration design | 25 |
| History-replay eval protocol + slicing | 25 |
| Architecture, scaling, failure cases | 20 |
| Deployment AWS/GCP/Azure + rollout | 15 |
| Cost/latency + communication | 15 |

## Closing

The core insight is that history and evidence compete for one fixed budget, so every turn quietly taxes the chunks until the gold evidence is packed out — same index, same reranker, wrong answer. Single-turn evals structurally cannot see this, and pooled averages hide it. So I would evaluate conversations, not questions: replay realistic histories, probe the same question at turn one, four, eight and sixteen, and gate launch on the turn-depth curve for correctness, in-prompt recall and rank-one drop rate. On the serving side, assembly becomes a versioned stage with budget arbitration — an evidence floor history cannot eat, a history cap that triggers evaluated compaction, tokenizer-accurate packing, and a manifest on every request so any answer can be audited to its exact prompt. Policy changes shadow first, then A/B by conversation. That converts a silent, turn-dependent failure into a measured curve with a floor under it.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Shyam Sundar D, LinkedIn post 2026-12-28 (seed: multi-turn history shrinks chunk space, turn 1 passes and turn 8 fails on the same index/reranker, single-turn eval misses it), with similar posts by Emmimal P Alexander (RAG breaking after a few turns; adaptive token budgets, memory decay) and Pinal Dave (whole-window budget split, history summarisation). No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dKj3vxh8
