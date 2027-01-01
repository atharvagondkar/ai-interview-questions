---
title: 'Learning on the spot: integrate an unfamiliar customer API in 90 minutes — docs, auth, pagination, errors, idempotent writes'
group: Latest — Dec 2026 update
order: 349
---

# Learning on the spot: integrate an unfamiliar customer API in 90 minutes — docs, auth, pagination, errors, idempotent writes

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**Candidate-reported learning format, practice-style. You are given documentation for a customer API you have never seen (simulated): OAuth client credentials, cursor pagination, inconsistent errors, rate limits, webhook callbacks. Build a working integration slice: authenticate, sync records incrementally, write back one update idempotently, handle failures. Narrate how you learn, not just what you code.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Answer points

- Docs triage: auth flow, pagination model, error taxonomy, rate limits, idempotency support, sandbox availability
- Spike smallest end-to-end call first; incremental sync with cursor/checkpoint persistence and resume
- Typed error handling: retryable vs validation vs auth; backoff with jitter and retry-after respect
- Idempotent write-back with keys and stored results; webhook signature verification and replay protection
- Contract tests against a fake; logging with correlation ids; secrets handling
- Handover: integration note, known API quirks, what production hardening remains

## Follow-ups with pointers

- API has no idempotency support? -> client-side dedupe, read-before-write, reconciliation
- Pagination duplicates under concurrent inserts? -> cursor semantics, dedupe by id, snapshot trade-offs
- Rate limit halved in production? -> queueing, prioritisation, customer conversation
- Auth tokens expire mid-sync? -> refresh flow, checkpoint resume proof
- Webhook arrives before API record visible? -> ordering tolerance, retry with backoff, eventual consistency stated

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

- Reading all docs before first call
- Retries without backoff or idempotency
- Secrets in code or logs
- No checkpoint: sync restarts from zero on failure
- Presenting reported format as official loop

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
