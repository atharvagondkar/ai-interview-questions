---
title: Prompting vs RAG vs fine-tuning vs agent
group: Forward Deployed Engineering
order: 111
---
# Prompting vs RAG vs fine-tuning vs agent

> Category: Applied AI judgement · Difficulty: medium · Company: — · Status: interviewer-published · Sourcename: Khyati Thakur — LinkedIn FDE interview questions (via research brief)

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Customer asks which approach to use. Give your decision framework with examples.

## Solution

### Points

- Prompting: behaviour/format with model knowledge sufficient. RAG: private/fresh knowledge + citations.
- Fine-tuning: consistent style/format, small-model distillation, latency/cost at volume. Agent: multi-step tool use with state.
- Sequence: start simplest, eval, escalate only on measured failure class.
- Total cost: data labelling, pipeline maintenance, eval burden per option — not just API price.

### Structure

- Decompose the vague ask into users, decisions and data before touching architecture — the crux is problem shape decides; escalate complexity on evidence.
- Interrogate data reality: sources, freshness, quality, ownership, permissions, and what is missing.
- Propose the smallest end-to-end slice that produces a measurable operational win, heuristics before heavy ML/LLM where they suffice.
- Design for the customer's environment: security boundary, identity, audit, deployment shape, failure behaviour.
- Prove it: pilot metrics, eval on real customer cases, human review loop, and acceptance criteria.
- Operate and hand over: monitoring, drift/quality alerts, runbook, training, and what the customer owns after you leave.

### Worked Example

Hypothetical worked example (illustrative numbers only): suppose the wedge cohort is 1,000 users/week and the current baseline succeeds 60% of the time. Target: lift success to 75% on the golden set with no guardrail regression, at ≤2× current cost per successful outcome. That means ~150 extra successful outcomes/week; if each is worth ₹500 of saved time/cost (hypothetical), the wedge is worth ~₹75,000/week against its serving + review cost — the comparison you present, with every number labelled an assumption to validate in the pilot.

## Diagram

```text
What is actually failing?
        |
        +-- behaviour/format, knowledge OK --> prompting
        +-- private or fresh knowledge -----> RAG + citations
        +-- consistent style, volume cost --> fine-tuning
        |     (or small-model distillation)
        +-- multi-step tool use with state -> agent
                        |
                        v
Start simplest; eval; escalate only on measured failure
                        |
                        v
Compare total cost: labelling, pipeline upkeep, eval burden
-- not API price alone
```

## Deep dive — derivations, edge cases and decision rules

Choose by failure class, not by fashion. Diagnose what is actually failing on an eval set: missing or stale *knowledge* points to retrieval, wrong *behaviour* (format, tone, policy) with adequate knowledge points to prompting or fine-tuning, and tasks needing *action* across systems point to agents. The economics then separate the options cleanly. Total cost per option is fixed cost plus volume times unit cost, $C(N) = F + N \cdot u$, where fine-tuning carries high $F$ (data curation, training, eval, re-training on drift) and low $u$, prompting the reverse, and RAG sits between with an index to maintain. Agents have a different failure mathematics: if each of $k$ steps succeeds with probability $p$, end-to-end success is roughly

$$P_{agent} \approx p^{k}$$

so eight steps at 97% each give $0.97^8 \approx 78\%$ task success before counting tool outages — agents must earn their complexity by doing something a single call cannot, and every added step is a tax. Fine-tuning, meanwhile, teaches behaviour and format reliably but is a poor database: facts baked into weights are hard to update, cite, or delete per-customer, which is why "fine-tune on our documents so it knows them" is the classic category error this question is hunting for. RAG's symmetric weakness is retrieval recall: generation quality is capped by whether the right chunk was fetched, so eval must score retrieval and generation separately or you will tune the prompt for a search bug.

**Hypothetical sensitivity (illustrative numbers only).** Suppose fine-tuning a small model costs a hypothetical ₹14 lakh all-in (labelling, training, evaluation, deployment) and then saves ₹0.85/request versus prompting a large model, at equal measured quality. Break-even volume is $14{,}00{,}000 / 0.85 \approx 16.5$ lakh requests; at 90,000 requests/month that is ~18 months — longer than a typical model-refresh cycle, so prompting wins despite the higher unit price. Sensitivity: at 400,000 requests/month break-even arrives in ~4 months and fine-tuning wins; if the saving is only ₹0.30/request, break-even stretches past 46 lakh requests and probably never lands. Now compare an agent for the same workflow: if it replaces a 6-step manual process but succeeds end-to-end 78% of the time with failures needing ₹900 of human rescue, expected rescue cost is $0.22 \times 900 = ₹198$ per task — the agent only wins if the manual process it replaces costs more than its inference plus that ₹198, a bar many demos never check.

Edge cases interviewers probe: "Knowledge changes daily" — RAG with incremental indexing, or fine-tuning will be stale on arrival. "Output must match a strict schema 99.9% of the time" — constrained decoding or fine-tuning, not hopeful prompting. "Per-customer data isolation" — retrieval with ACLs, since fine-tuned weights cannot unlearn one tenant. "Agent wants to send the email itself" — irreversible actions need approval gates and idempotency keys, whatever the demo showed. "Latency budget is 800ms" — that eliminates multi-step agents and large-context RAG alike; small fine-tuned or distilled models enter. "We have 50 labelled examples" — prompting with few-shot examples, because fine-tuning on 50 examples mostly memorises noise.

Decision rules: if failures are predominantly missing facts, fund retrieval before any training. If volume is below the fine-tuning break-even over the model's expected lifetime, stay with prompting. If $p^k$ for the proposed agent is under the current human success rate, add verification steps or cut steps before shipping. If data must be deletable per customer or citable per answer, RAG is mandatory and fine-tuning is disqualified for that content. If a simpler option is within 2 points of the complex one on the eval set, ship the simpler one and revisit only when the failure class changes.

### Sources

- Lewis et al., Retrieval-Augmented Generation (arXiv:2005.11401): https://arxiv.org/abs/2005.11401
- Hu et al., LoRA (arXiv:2106.09685): https://arxiv.org/abs/2106.09685

## Rubric

- **Decomposition & clarifying questions** — 25 pts
- **Data reality & integration design** — 20 pts
- **Pragmatic MVP & measurable win** — 20 pts
- **Security, permissions, deployment fit** — 15 pts
- **Pilot proof, evals, handover** — 10 pts
- **Customer communication** — 10 pts

## Angle

problem shape decides; escalate complexity on evidence

## Follow Up Chain

- **What is the single metric you would report weekly, and what guardrail would make you roll back?** — Tie it to problem shape decides; escalate complexity on evidence; name a quality/safety guardrail, not just engagement, and a pre-committed rollback threshold.
- **Where does this break first at 10× scale or 10× cost pressure?** — Start from: Fine-tuning: consistent style/format, small-model distillation, latency/cost at volume. Agent: multi-step tool use with state. Then name the bottleneck (latency, cost, data quality, trust) and the mitigation you would fund first.
- **How do you evaluate quality before launch — what does your golden set look like?** — Stratified real cases incl. edge/adversarial slices, human-labelled rubric, inter-rater check, and a ship bar per slice — not one average score.
- **What is the worst realistic failure, who is harmed, and what is the containment?** — Build on: Sequence: start simplest, eval, escalate only on measured failure class. Containment = detection signal, blast-radius limit, human escalation, and user-visible recovery.
- **What would you deliberately not build in v1, and what evidence would change your mind?** — Cut scope to the wedge that proves the core hypothesis; name the falsifying evidence and the decision date.
- **A senior stakeholder demands the opposite approach. How do you handle it?** — Anchor on evidence around problem shape decides; escalate complexity on evidence: propose a time-boxed experiment with agreed success criteria instead of arguing opinions.

## Alternate Answers

#### Title

Rules + light ML before LLM

#### When

Wins when decisions must be auditable or data is thin: deterministic heuristics ship fast, create labelled outcomes, and tell you exactly where problem shape decides; escalate complexity on evidence needs a model.
#### Title

Batch/offline pipeline instead of real-time

#### When

Wins when decisions tolerate hours of latency: far cheaper, easier to validate and backfill; real-time wins only when the operational decision window is minutes.

## Trap List

- Jumping to a solution before clarifying the user, constraints and success metric for “Prompting vs RAG vs fine-tuning vs agent”.
- Reporting one average quality/engagement number with no slices, guardrails or failure analysis.
- Ignoring cost, latency, permissions or who is accountable when the system is wrong.
- Claiming certainty you do not have — interviewers reward labelled assumptions and a plan to validate them.

## Spoken Closing

“To close: the core of this is problem shape decides; escalate complexity on evidence. I would start by prompting: behaviour/format with model knowledge sufficient. RAG: private/fresh knowledge + citations. I would prove quality on a stratified golden set before launch, roll out in stages with a pre-committed rollback guardrail, and judge success on the outcome metric — not on demo quality. The biggest risk is a confident failure at scale, so containment and human escalation are designed in from day one, not bolted on. If the evidence contradicts the wedge, I would cut scope rather than defend the plan.” (Aim: 60–90 seconds, calm pace, end on the decision rule.)
