---
title: When is RAG the wrong tool?
group: Forward Deployed Engineering
order: 104
---
# When is RAG the wrong tool?

> Category: Applied AI judgement · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A customer insists on RAG. When is RAG the wrong tool, and what do you propose instead?

## Solution

### Points

- Wrong when: data is structured (use SQL/analytics), corpus tiny (long context), behaviour/format issue (fine-tune/prompt), exact-match/compliance lookup (deterministic search).
- Diagnose failure mode first: knowledge, reasoning, format, freshness, permissions — each has a different fix.
- Propose alternative with eval comparison on their cases; let evidence persuade, not architecture fashion.
- Cost/latency/maintenance of RAG (indexing pipeline forever) stated honestly.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is matching technique to problem shape.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
Customer insists on RAG --> diagnose failure class first
        |
        +-- structured data ------> SQL / analytics
        +-- tiny corpus ----------> long context
        +-- behaviour/format -----> prompt or fine-tune
        +-- exact-match lookup ---> deterministic search
        +-- private/fresh facts --> RAG (citations needed)
                        |
                        v
Eval each candidate on the customer's own cases
                        |
                        v
State RAG's forever cost: indexing pipeline + maintenance
```

## Deep dive — derivations, edge cases and decision rules

Decompose end-to-end correctness before arguing about architecture. For a retrieval-augmented answer to be right, retrieval must surface the needed evidence and the generator must use it faithfully, so approximately:

$$P(\text{correct}) \approx P(\text{evidence retrieved})\times P(\text{faithful use}\mid\text{retrieved}) + P(\text{correct from parametric knowledge})$$

Each factor has a different fix, and RAG only moves the first. If evaluation shows retrieval recall@k is $0.95$ but answers are still wrong, the bottleneck is generation, prompting or reasoning, and a bigger index buys nothing. Conversely, if the knowledge is already in the model's weights and the failures are format, tone or refusal behaviour, fine-tuning or prompt work is the lever and retrieval adds latency and a maintenance surface for zero gain. Data shape decides other cases. Structured questions ("total refunds by region last quarter") need aggregation over all rows; retrieval returns a sample of similar-looking rows and the model hallucinates a total, whereas text-to-SQL over a governed schema computes the exact answer. Exact-match compliance lookups (a policy clause, a dosage table) need deterministic search with versioning, because a near-miss chunk is a wrong answer with high confidence. Tiny, stable corpora invert the usual logic: if the whole corpus fits in context, long-context prompting removes the retrieval failure mode entirely, at per-query token cost. Freshness cuts the other way — knowledge that changes daily and must be cited is precisely where RAG earns its keep, because fine-tuning bakes in a snapshot and long context still needs the documents fetched from somewhere. Permissions are a hard constraint, not a feature: if document-level ACLs cannot be enforced at retrieval time, RAG over a mixed-permission corpus is a data-leak design, whatever its accuracy.

**Hypothetical worked example (invented figures).** A customer has $400$ policy documents totalling about $1.6$M tokens and $300$ questions/day. Option A, long context: assume a curated $120{,}000$-token pack per query at a hypothetical blended input price of $\$3$ per million tokens, costing $\$0.36$/query or $\$108$/day. Option B, RAG: indexing pipeline and vector store cost a hypothetical $\$900$/month amortised, plus retrieval and a $4{,}000$-token context per query costing about $\$0.012$/query, i.e. $\$3.60$/day plus $\$30$/day fixed $=\$33.60$/day. RAG is cheaper at this volume. Break-even query volume: long-context cost is $0.36Q$ per day; RAG is $30+0.012Q$. Setting equal, $Q=30/0.348\approx86$ queries/day. Below roughly $86$ queries/day, long context wins on cost and simplicity; above it, RAG's fixed cost amortises. Sensitivity: halving input prices raises break-even to about $172$ queries/day; a $40{,}000$-document daily-updated corpus collapses the curated-pack assumption entirely. Accuracy break-even matters too: if long-context answers score $4$ points higher on the customer's eval set and each wrong answer costs $\$25$ in rework, at $300$ queries/day that is $0.04\times300\times25=\$300$/day of error cost, dwarfing the $\$74.40$/day serving saving — so the cheaper architecture is the expensive one until retrieval quality closes the gap.

Probes: "Our board already bought a vector database." Acknowledge the sunk cost, then propose a two-week bake-off on their own labelled cases with pre-agreed metrics; evidence depoliticises the argument. "Fine-tune on our documents so it just knows." Explain that fine-tuning teaches behaviour and style far more reliably than facts, and facts learned that way cannot be cited, updated or deleted on demand. "RAG worked in the vendor demo." Ask for recall@k on adversarial, permissioned, multi-hop cases from real tickets, not demo questions. "What if we do both?" Hybrid is often right: SQL for aggregates, deterministic lookup for clauses, RAG for unstructured explanation — routing by question class, with the router itself evaluated.

Decision rules: if the corpus fits in context and query volume is below your computed break-even $Q^*$, then start with long context and skip the index; if questions require aggregation, joins or exact totals, then route to SQL/analytics and never let retrieval approximate arithmetic; if failures persist when gold evidence is placed directly in the prompt, then fix generation or fine-tune — retrieval investment cannot help; if documents change faster than you can re-index and verify, or ACLs cannot be enforced per chunk, then do not ship RAG until those are solved, regardless of demo quality.

### Sources

- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: https://arxiv.org/abs/2005.11401
- Thakur et al., BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models: https://arxiv.org/abs/2104.08663

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

matching technique to problem shape

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to matching technique to problem shape; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Diagnose failure mode first: knowledge, reasoning, format, freshness, permissions — each has a different fix. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Propose alternative with eval comparison on their cases; let evidence persuade, not architecture fashion. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around matching technique to problem shape: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where matching technique to problem shape needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “When is RAG the wrong tool?”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is matching technique to problem shape. I would start by wrong when: data is structured (use SQL/analytics), corpus tiny (long context), behaviour/format issue (fine-tune/prompt), exact-match/compliance lookup (deterministic search). I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
