---
title: API dies halfway across three systems: state, saga and safe resume
group: Forward Deployed Engineering
order: 133
---
# API dies halfway across three systems: state, saga and safe resume

> Category: Agents / orchestration · Difficulty: hard · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

A multi-system workflow at a customer — say CRM update, billing change, then a notification — fails after step two of three. How do you design state, validation and recovery so the workflow resumes safely instead of leaving the customer's systems inconsistent or re-running steps that already landed?

## Angle

Distributed-systems thinking applied to agent workflows: sagas, checkpoints, compensation.

## Model solution — key points

- Persist workflow state outside the model: a durable state machine (step, inputs, outputs, status, idempotency key per step) in a database/queue — the LLM's context window is not your transaction log, and a process restart must not lose the plot.
- Checkpoint after every committed step and make each step idempotent, so resume means 'continue from step three' rather than 'replay everything and hope dedupe saves us'.
- Design compensation, not rollback: distributed systems rarely offer true rollback, so define the undo for each step in advance (void the billing change, revert the CRM field, send a correction) and decide per failure whether to compensate backwards or roll forward to completion.
- Validate before committing each step and re-validate on resume — the world changed while you were down: re-read current state, check preconditions still hold, and branch if a human already fixed it manually.
- Handle the ambiguous step explicitly: if step two timed out, you don't know if it landed. Query the target system by idempotency key / external reference before deciding to retry, compensate or proceed.
- Surface partial completion honestly: an operator view showing exactly which systems are updated, which are pending, and the one-click resume/compensate actions — plus alerting when a workflow sits in a partial state beyond an agreed SLA.

## Worked example

Onboarding workflow, 3 systems, 500/day. Billing API outage leaves 41 workflows with CRM updated but billing+notification pending. Because each step checkpointed with idempotency keys, resume after the outage completes 39 automatically, 2 are flagged because a human had manually edited billing meanwhile (precondition re-check catches it) and go to an operator. Zero duplicate billing changes; partial-state age alert fires at 30 minutes, well before customers notice.

## Alternates — when each wins

- **Roll-forward only** — When every step is eventually completable and compensation is riskier than finishing — queue and retry until done, with alerting.
- **Single-system-of-record redesign** — When inconsistency keeps recurring: write once to one system and sync outward via events, shrinking the saga to one commit.

## Common traps

- Treating the agent's conversation history as the state store — it evaporates on restart and can't be queried.
- Assuming rollback exists across vendor APIs; compensation must be designed per step.
- Blindly retrying the ambiguous step and double-applying it.
- Hiding partial completion behind a green 'workflow ran' status.

## Follow-ups

- **Two workflows for the same customer run concurrently and interleave steps. Now what?** — Per-entity locking/serialisation key, optimistic concurrency (version checks), or partition the queue by customer ID.
- **Compensation itself fails. How deep does this go?** — Bounded retries, then a manual-intervention queue with full state; design compensations to be idempotent and simpler than the forward step.
- **When is a workflow engine (Temporal-style) worth it vs hand-rolled state?** — Long-running, multi-day, human-in-the-loop or many-step workflows justify it; short 3-step flows may not — weigh ops burden at the customer site.
- **How do you version the workflow when the customer changes requirements mid-flight?** — Pin in-flight instances to their starting version, deploy new version for new instances, migrate only if safe and tested.
- **What if the customer forbids storing workflow state in your cloud?** — State in their VPC/database, encryption, retention/deletion policy agreed up front — a deployment constraint to surface in discovery, not go-live week.
- **How do you prove consistency to a sceptical customer IT team?** — Reconciliation report: counts and checksums across systems, sampled end-to-end traces, partial-state dashboard they can open themselves.

## Closing (60–90 seconds)

Halfway failures are the normal case, not the exception. Durable state, idempotent steps, designed compensation and honest partial-state visibility — that's what makes a multi-system agent workflow safe to run in someone else's business.

## Source

Paraphrased from: Reshma Sriraman (LinkedIn, 2026-11-10): FDE probes — API fails halfway through a multi-system workflow, state/validation/error recovery — [source post](https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K)
