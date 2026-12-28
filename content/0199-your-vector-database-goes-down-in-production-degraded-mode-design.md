---
title: Your vector database goes down in production: degraded-mode design
group: AI Engineering
order: 199
---
# Your vector database goes down in production: degraded-mode design

> Category: Production AI / resilience · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Your RAG product's vector database becomes unavailable during peak traffic. Design the degraded behaviour users should experience, the fallbacks behind it, and the architecture changes that stop a single component outage from becoming a total product outage.

## Angle

From the author's 20 production-AI questions; curated set. Tests failure-mode design rather than happy-path RAG.

## Model solution — key points

- Decide the user-visible contract first: answers continue with reduced grounding and clear signalling, or the product switches to search/human handoff; silently answering from model memory while presenting it as grounded is the worst option.
- Layer fallbacks by fidelity: replica or secondary index, lexical BM25 search over the same corpus, cached answers for frequent queries, then a constrained model-only mode with explicit uncertainty, then graceful refusal with support routing.
- Make failure detection fast and boring: health checks, timeouts and circuit breakers on retrieval so requests fail over in milliseconds instead of queueing behind a dead dependency and cascading into the API tier.
- Protect the rest of the system: bulkheads and rate limits so retry storms do not crush the recovering database or the LLM provider quota; exponential backoff with jitter and a cap on concurrent retrieval calls.
- Preserve correctness signals in degraded mode: drop citations you cannot verify, label answers as ungrounded or based on cached content with timestamps, and disable high-stakes answer categories entirely until retrieval returns.
- Architect for the next outage: replicated index across zones, infrastructure-as-code rebuild from source documents with a tested restore time, versioned indexes with alias rollback, and ingestion that can replay from the document store.
- Rehearse it: game days that kill the vector DB in staging, alerts on empty-retrieval rate and fallback activation, and runbooks covering failover, customer communication and post-incident data checks.
- Measure the degraded mode like a feature: task success, refusal rate, latency and cost during fallback, so leadership sees the price of the outage and the value of redundancy investment.

## Worked example

Peak traffic, primary vector DB unreachable: circuit breaker opens within seconds, traffic shifts to BM25 lexical search plus cached top answers, citation badges switch to 'source search degraded', regulated answer categories refuse with human handoff, and p95 latency stays bounded because retrieval timeouts are short. Recovery replays ingestion deltas, verifies index counts, then aliases traffic back.

## Alternates — when each wins

- **Read-replica failover** — Use when the index is the critical path and budget allows: synchronous-enough replicas with tested promotion.
- **Search-only degraded mode** — Use when ungrounded answers are unacceptable: return ranked source passages and human handoff instead of generation.

## Common traps

- Failing open into ungrounded generation presented as normal answers.
- Retries without backoff or circuit breakers causing a self-inflicted cascade.
- A fallback that has never been load-tested or rehearsed.
- No rebuild path from source documents if the index itself is corrupted.
- Hiding the degradation from users and support teams.

## Follow-ups

- **How do you prevent RAG hallucinations generally, not just during outages?** — Grounded prompts with citations, relevance thresholds and abstention, faithfulness evaluation, and answer verification against retrieved passages.
- **How do you evaluate quality without perfect ground truth?** — Proxy metrics, calibrated LLM judges, human sampling and behavioural signals combined into an eval suite; no single metric is trusted alone.
- **How do you defend agents against prompt injection?** — Untrusted content as data, least-privilege tools, approval gates, output validation and injection-specific red-teaming.
- **LangGraph versus plain Python workflow: how do you choose?** — Plain code for fixed flows you can test deterministically; a graph framework when state, branching, checkpointing and human interrupts justify the abstraction.
- **What happens when your primary model provider fails?** — Multi-provider or model fallback with capability-aware routing, degraded prompts tested per model, and queueing for non-urgent work.
- **How do multi-agent race conditions show up and how do you prevent them?** — Shared state written concurrently; use single-writer ownership, versioned state, idempotent operations and explicit handoff contracts.

## Closing (60–90 seconds)

Resilience is a product decision made in advance: define the degraded contract, layer fallbacks by fidelity, and rehearse the outage before users do it for you.

## Source

Paraphrased from: Haris khan — LinkedIn — [source post](https://www.linkedin.com/posts/haris-khan-413893325_aiengineering-mlops-llm-activity-7517445071466635264-nBvt)
