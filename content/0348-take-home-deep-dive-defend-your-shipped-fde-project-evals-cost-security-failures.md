---
title: 'Take-home deep dive: defend your shipped FDE project — evals, cost, security, failures and what you would rebuild'
group: Latest — Dec 2026 update
order: 348
---

# Take-home deep dive: defend your shipped FDE project — evals, cost, security, failures and what you would rebuild

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Production deep-dive on your own portfolio project (portfolio ladder rung of your choice). Defend architecture, evaluation design, cost per successful task, security and data handling, worst failure, and rebuild decisions. Practice-style; bring artefacts, not adjectives. Salary/role context if probed: primary bands only, with level/city/currency caveats.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Answer points

- Problem and customer constraint in two minutes; what was simulated labelled simulated
- Architecture trade-offs: deterministic vs agentic steps, integration boundaries, idempotency and auth
- Eval design: golden set construction, metrics with n and method, failure taxonomy, gate decisions
- Cost per successful task incl. retries; latency percentiles; where the money actually goes
- Security: tenant isolation tests, data retention, egress, secrets, audit
- Worst failure story with trace evidence and fix; what you would rebuild and what you would keep
- Adoption/handover: who operates it without you, playbook proof

## Follow-ups with pointers

- Golden set was too easy? -> adversarial cases, distribution shift plan
- Cost doubles at customer scale? -> routing, caching, budget ceilings with overshoot honesty
- Customer security team rejects your model provider? -> deployment alternatives, restricted egress
- Eval passes but users hate it? -> adoption metrics vs model metrics diagnosis
- Why FDE, given travel and ambiguity? -> primary JD realities: travel 25-50% on some postings, customer-premises work, outcome ownership

## Deployment — AWS/GCP/Azure

Deploy inside the customer account/VPC where required: private endpoints, customer IdP/SSO, secrets in the customer manager, restricted-egress allowlist, logs and metrics staying in the customer account, IaC with rehearsed rollback. Per-cloud service names differ; the constraints do not. Cross-link SD customer-VPC, restricted-egress, security-review and handover pages from the SD index.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Rubric /100: problem framing and constraints 20, correct core solution 30, failure/idempotency/security handling 20, evaluation and evidence 15, communication and handover 15. Practice-style, company —, not reported as asked anywhere.

$$\text{score}=\text{correctness}+\text{constraints}+\text{evidence}+\text{communication},\quad \text{hypotheticals labelled}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Invented clients or metrics
- Demo without eval set or failure log
- Cost per request instead of per successful task
- Security hand-waving
- Salary hype quoted without caveats

## Practice

Rehearse aloud timed; then re-run with one constraint changed (scale, egress, approval, tenant isolation) and note what breaks.

Cross-links: Interview FDE run 0065-0128 in this bank; Eng FDE block 0438-0455 and portfolio ladder on the AI Engineering site.

## Sources

- [Anthropic FDE US (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)
- [Anthropic FDE London (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5423029008)
- [Anthropic candidate AI-usage guidance](https://www.anthropic.com/candidate-ai-guidance)
- [OpenAI FDE Seattle (primary, variant-specific)](https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/)
- [OpenAI interview guide (general, not FDE-specific)](https://openai.com/interview-guide/.)
- [Palantir careers Echo/Delta/Dev (primary)](https://www.palantir.com/careers)
- [Palantir phone interview (primary)](https://www.palantir.com/careers/getting-hired/the-phone-interview/)
- [Palantir navigating open-ended questions (primary)](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)
- [MCP official intro](https://modelcontextprotocol.io/docs/2025-06-18/getting-started/intro)
- [Seed post (provenance only, author claim)](https://www.instagram.com/p/DhAm4HEDFuT/)
