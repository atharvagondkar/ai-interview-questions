---
title: 'Deploy a RAG copilot where the customer only evals single-turn: history replay, token budget, assembly manifest'
group: Forward Deployed Engineering
order: 265
---
# Deploy a RAG copilot where the customer only evals single-turn: history replay, token budget, assembly manifest

> Category: Enterprise deployment / RAG evaluation · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

You are the forward deployed engineer deploying a RAG copilot inside a customer whose acceptance eval is a spreadsheet of single-turn questions with expected answers. Their real users will have long multi-turn sessions over messy internal documents. How do you get to a deployment that will actually hold up: what do you add to their eval without dismissing it, how do you set the token budget and packing policy for their corpus, what audit/manifest do you build for their compliance team, and how do you sequence pilot, acceptance and handover?

## Angle

their eval proves turn 1; your job is to prove turn 8 in their environment, with receipts

## Model solution — key points

- Respect the spreadsheet, then extend it: their single-turn set encodes real expected answers and stakeholder trust — keep it as the regression floor. Add a second acceptance layer: multi-turn history-replay cases built from their actual workflows (shadow users, support transcripts, workshop scripts), where the same probe question is asked after realistic history at several depths. Frame it as protecting their sign-off: the spreadsheet proves the copilot can answer; replay proves it still answers in session 40 minutes in.
- Interrogate corpus reality before tuning anything: document sizes and variance (fat policy PDFs vs short wiki pages), tables/appendices, permission model per chunk, freshness/versioning, languages. Chunk-size distribution drives packing policy: heterogeneous corpus -> span extraction for oversized top chunks + skip-pack with relevance floor; homogeneous -> stop-at-oversized may be fine. Measure, do not assume: histogram of rendered chunk token counts (chunk + header/metadata) with the deployment model's tokenizer.
- Set the token budget as an explicit contract: window minus system/tools, minus output reserve, minus question, split between history cap and evidence floor, all counted with the called model's tokenizer including separators, citation tags and metadata headers. Agree the numbers with the customer in writing (they are cost and quality levers): evidence floor that history cannot eat, history compaction trigger, per-turn token cap for pasted documents. Show the arithmetic on their longest real session so the turn-8 squeeze is visible before go-live.
- Build the assembly manifest as the audit artefact: per answer, included chunk IDs with rank, source document/version, permission basis, token cost; dropped chunks with reason codes; policy/model/tokenizer versions; section token totals. Compliance gets reproducible answers (same manifest + model version -> same prompt), security gets proof permission-filtered chunks were withheld, support gets a debug trail that is not 'the model said so'. Store manifests inside the customer boundary with their retention policy; chunk IDs and counts, not raw text, where possible.
- Pilot design: one team, real long sessions, success criteria agreed up front — correct cited answer rate sliced by turn depth, rank-1/2 drop rate ceiling, citation presence, latency and cost per successful task, plus their spreadsheet score unchanged. Instrument from day one; weekly review of the turn-depth curve and drop reasons with the customer champion. Shadow-mode any packing-policy change before it touches users.
- Failure rehearsals in their environment: oversized rank-1 chunk, budget smaller than one chunk (fail loudly, never empty context), provider truncation, permission change mid-session, stale document version retrieved, history summary losing a negation. Each becomes a test in their CI/runbook, not a surprise in production. Canary markers on the wire payload prove the question and citations survive assembly.
- Handover: assembler policy as versioned config they own, dashboards (drop-by-rank x turn depth, in-prompt recall, cost by depth) with alert thresholds, runbook for the top drop reasons, eval sets (spreadsheet + history replay) wired into their release gate, and training for their admins on reading a manifest. Exit criteria: their team can diagnose a wrong answer to stage (retrieval vs assembly vs generation) without you.
- Commercial honesty: if their acceptance stays single-turn only, document the residual risk in writing — late-session quality unmeasured — with the replay option priced/scoped. Never let a green spreadsheet be sold internally as proof of session quality; your credibility at renewal depends on turn 8, not turn 1.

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

Hypothetical numbers, labelled as such: customer spreadsheet 200 single-turn questions, copilot scores 91% correct with citations — acceptance-ready on paper. Corpus audit (hypothetical): rendered chunk sizes p50 420 tokens, p90 1,450, max 6,800 (policy appendices); headers/separators add ~9% on top of raw text. Budget contract (hypothetical): window 32,768; system+tools 3,100; output reserve 1,500; evidence floor 4,000; history cap 12,000 with compaction at 9,000; question+overhead ~400. History-replay pilot: 60 probe questions x depths 1/4/8/12 from real workflow scripts (hypothetical results): correct cited 90% / 87% / 74% / 63% before fixes, rank-1 drop rate 0.4% -> 6.2% by depth 12, driven by oversized policy chunks skip-dropped as history grew. After span extraction for top-2 chunks + evidence floor enforcement + dedupe-before-budget: depth-12 correct cited 84%, rank-1 drop 0.6%, spreadsheet score unchanged at 91%, cost per successful task +6% — presented to the customer as the price of late-session reliability, with manifests to audit every number.

## Alternates

- **Full replay acceptance gate before go-live.** Wins with regulated/high-trust deployments and long sessions: slower sign-off, far fewer late-session surprises. Loses when time-to-value pressure is extreme and sessions are genuinely short.
- **Pilot-first with replay built during pilot.** Wins when the customer needs proof of value fast: spreadsheet gate to pilot, replay + manifest gates to scale-up, residual risk documented. Loses if pilot users are unrepresentative short-session users — then pilot success misleads.

## Traps

- Dismissing their spreadsheet eval as naive: you lose trust and the expected-answer ground truth it contains; extend, do not replace.
- Tuning chunking/retrieval while assembly silently drops rank 1: their corpus variance makes packing the binding constraint.
- Budgeting in words or chars/4, or forgetting headers/separators/citation tags: the provider truncates and compliance cannot reproduce the prompt.
- No manifest: compliance cannot audit, support cannot debug, and every wrong answer becomes an opinion contest.
- Declaring pilot success on pooled quality: long-session users are exactly the power users who will churn or escalate.

## Follow-ups

**1. Customer refuses history-replay eval, citing time. What do you do?**
Shrink it: 20 probes x 3 depths from their top workflows, built by you from transcripts they already have; show one live turn-8 failure of their own spreadsheet question after realistic history — seeing beats arguing. Document residual risk if still refused.

**2. Their compliance team wants the exact prompt for every answer. Manifest or full prompt storage?**
Manifest + versioned templates/chunk store can reconstruct the prompt deterministically without storing raw customer text everywhere; if regulation requires verbatim retention, store encrypted inside their boundary with retention/deletion policy agreed.

**3. Permissions differ per user and change mid-session. Assembly implications?**
Permission filter before rerank/packing with reason-coded drops, re-check at assembly time not just retrieval, manifest records permission basis per chunk; cached prompts/manifests must respect ACL changes.

**4. How do you price the evidence floor to a cost-sensitive customer?**
Cost per successful task by turn depth, before/after; floor raises input tokens but cuts retries, escalations and wrong-answer rework — present both curves and let them choose the floor with eyes open.

**5. What breaks first when they roll from pilot team to whole company?**
Corpus variance (new document types), longer sessions, permission complexity, and cost at depth; gate rollout on replay set expanded per department and drop-by-rank alerts per segment.

**6. Handover: what must their team be able to do without you?**
Read a manifest to localise a wrong answer to retrieval/assembly/generation, run spreadsheet + replay gates, change packing policy via versioned config with shadow comparison, and respond to rank-1 drop alerts from the runbook.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Eval extension without dismissing customer | 25 |
| Corpus/budget/packing for their environment | 25 |
| Manifest/audit for compliance | 20 |
| Pilot, acceptance, handover sequencing | 20 |
| Commercial honesty + communication | 10 |

## Closing

Their spreadsheet proves the copilot can answer at turn one; my job is to prove it still answers at turn eight, inside their corpus, their permissions and their compliance rules. So I keep their eval as the regression floor and add realistic-history replay built from their real workflows, probing the same questions at increasing depth. I audit chunk-size variance, then set the token budget as a written contract — evidence floor, history cap, output reserve — counted with the real tokenizer including headers and separators, with span extraction so an oversized top chunk is rescued instead of silently dropped. Every answer ships with an assembly manifest: included and dropped chunks with rank, reason, source version and permission basis, so compliance can reproduce the prompt and support can localise any wrong answer to retrieval, assembly or generation. Pilot success is judged on the turn-depth curve, not a pooled average, and handover means their team can run both eval gates and read a manifest without me. That is how a green spreadsheet becomes a deployment that survives real sessions.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Shyam Sundar D, LinkedIn post 2026-12-28 (seed: evaluate with realistic chat history; count tokens with the model's tokenizer including separators/metadata; track drop rate by rerank position) and similar post by Alex Matos, 2026-09-07 (context assembly as a real, owned architecture stage; dedupe before budgeting). No company attribution; author claims unverified.
- Source: https://www.linkedin.com/posts/alexandre-matos_i-have-spent-the-last-few-years-building-activity-7502788737714638848-S1qL
