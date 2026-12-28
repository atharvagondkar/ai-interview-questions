---
title: Bank chatbot that cannot send financial data to a third-party model provider
group: AI Engineering
order: 136
---
# Bank chatbot that cannot send financial data to a third-party model provider

> Category: Security / regulated deployment · Difficulty: very hard · Company: DCB Bank · Status: single report

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a GenAI assistant for a regulated bank where customer financial data must not leave the bank's control or be sent to third-party LLM providers. Cover model hosting, retrieval, PII handling, auditability, and how you would still ship something useful rather than a locked-down demo.

## Angle

Seed theme was Citi, but the dossier found no Citi post by this author; this is her reported DCB Bank regulated-banking question, attributed honestly. Tests data-residency architecture under real constraints.

## Model solution — key points

- Start from data classification, not the model: separate public product information, internal policy, and customer financial/PII data, because each tier gets a different architecture; most useful banking answers can be grounded in the first two tiers without touching account data at all.
- Host the model inside the bank's boundary: an open-weight model served on private cloud or on-prem GPUs (or a provider VPC with contractual no-retention/no-training and region pinning if policy allows), with network egress denied by default so prompts physically cannot leave.
- Keep retrieval inside the firewall too: self-hosted vector database and embedding model, permission-aware indexing so a user only retrieves documents their role allows, and document-level ACLs enforced at query time, not just hidden in the UI.
- Minimise and scrub what enters the prompt: tokenise or mask account numbers and identifiers before inference, fetch account facts through internal APIs as structured fields rather than pasting statements into context, and never log raw prompts containing PII.
- Make every answer auditable: log query, retrieved document IDs/versions, model and prompt versions, and output under the bank's retention rules, so compliance can reconstruct why the assistant said what it said on a given date.
- Constrain the blast radius: read-only tools by default, no transaction execution from free-text generation, deterministic confirmation flows for any state-changing action, and human handoff for disputes, advice-boundary questions and low-confidence answers.
- Evaluate like a bank, not a demo: golden sets for policy accuracy, refusal behaviour on advice/out-of-scope requests, PII-leakage red-teaming (including prompt injection via retrieved documents), and latency/cost on the self-hosted stack you actually own.
- Plan operations honestly: GPU capacity and patching, model/version upgrades with regression gates, index freshness for policy changes, and a kill switch that degrades to search-plus-human support rather than failing open.

## Worked example

A customer asks why a charge was declined. The assistant authenticates the session, calls an internal API for the decline reason code (structured, no statement text), retrieves the relevant public/internal policy chunk from the in-firewall index, and generates an explanation citing the policy section. The account number never enters the prompt; the audit log stores the reason code, policy version and answer for review.

## Alternates — when each wins

- **Provider-VPC variant** — Use if the bank allows a cloud provider under strict residency/no-retention terms: same tiering and ACLs, but managed serving with contractual and network controls.
- **Public-content-only first release** — Use to de-risk launch: answer from public product/policy content with no account data, prove evals and audit, then add authenticated account facts.

## Common traps

- Proposing a public API model with a vague 'we will anonymise' promise and no egress control.
- Scrubbing PII only at the UI while raw data still reaches logs or the vector index.
- Forgetting permission-aware retrieval, so staff or customers can surface documents they should not see.
- Letting the model execute transactions or give regulated financial advice without gates.
- Ignoring who patches, scales and upgrades the self-hosted stack.

## Follow-ups

- **The self-hosted open model is noticeably weaker than a frontier API model. How do you close the gap?** — Narrow the task, ground heavily in retrieval, fine-tune/distil on bank-approved data inside the boundary, route only non-sensitive public-content queries externally if policy permits, and measure the quality gap on your golden set rather than assuming it.
- **How do you stop prompt injection arriving inside a retrieved document?** — Treat retrieved text as data, not instructions: instruction hierarchy in the system prompt, sanitise/segment document content, least-privilege tools, output validation, and red-team tests with planted instructions in the corpus.
- **What do you log for audit without creating a new PII liability?** — Log identifiers, versions, hashes and redacted fields with strict retention and access control; store the minimum needed to reconstruct decisions, encrypted, inside the same boundary.
- **How do you handle a policy document that changed yesterday?** — Versioned ingestion with effective dates, incremental re-indexing, cache invalidation, and answers citing the version in force; test with questions whose correct answer changed.
- **When should the assistant refuse or hand off to a human?** — Low retrieval confidence, advice/regulated-boundary requests, disputes, suspected fraud, or any state-changing action without deterministic confirmation; make handoff carry the transcript and citations so the customer does not repeat themselves.
- **How would you prove to compliance that data never leaves?** — Architecture evidence: network egress rules, provider contracts/no-retention terms if any external component exists, data-flow diagram per tier, pen-test and DLP monitoring, plus audit logs they can sample.

## Closing (60–90 seconds)

The design principle is tiering: keep sensitive data inside the boundary by architecture, not by promise, ground answers in permissioned retrieval, and make every response reconstructable for audit.

## Source

Paraphrased from: Akhila G — LinkedIn — [source post](https://www.linkedin.com/feed/update/urn:li:share:7494184356840648704)
