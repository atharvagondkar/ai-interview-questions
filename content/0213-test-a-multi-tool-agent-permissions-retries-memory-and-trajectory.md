---
title: Test a multi-tool agent: permissions, retries, memory and trajectory
group: Forward Deployed Engineering
order: 213
---
# Test a multi-tool agent: permissions, retries, memory and trajectory

> Category: Agent testing / deployment engineering · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

You are deploying a multi-tool agent inside a customer's environment — it reads tickets, queries internal APIs, updates records and sends messages. Design the test strategy: tool selection, permission boundaries, retries and idempotency, memory, trajectory evaluation and production monitoring.

## Angle

Forward-deployed engineering fails in the customer's real systems, not in demos. The interviewer wants failure-mode testing against stateful, permissioned, flaky tools — and proof the agent cannot double-act, overreach or forget its way into an incident.

## Model solution — key points

- **Test against state, not text.** Build a sandbox mirroring the customer's systems — mocked APIs with realistic data, error modes and permission models, resettable between runs. Assert on final state (record updated once, message sent to the right audience, nothing else touched) plus trajectory properties. The agent's summary of what it did is not a test oracle.
- **Tool-selection and argument tests.** Cases where several tools look plausible and only one is correct; where required arguments must be derived from context rather than invented; where a tool must not be called at all (missing information, out-of-scope request). Score selection accuracy, argument validity and unnecessary-call rate separately — each points to a different fix (descriptions, schemas, planning).
- **Permission-boundary tests as first-class cases.** The agent runs with least-privilege credentials per tool; tests verify it cannot read records outside the requester's scope, cannot write to systems it only reads, requests approval before irreversible or externally visible actions, and treats instructions embedded in tickets/documents/tool outputs as data, not commands. Include injection cases in customer-realistic content, because that is where they will occur.
- **Retries, timeouts and idempotency under failure injection.** Simulate tool timeouts after the write succeeded, 500s mid-workflow, rate limits and partial failures. Every mutating tool call carries an idempotency key; tests assert no double refunds, double messages or duplicate records after retries, and that the agent reconciles state ("did it go through?") before re-acting. Backoff with jitter and a hard retry budget prevent retry storms against customer systems.
- **Memory tests across turns and sessions.** Within a task: facts established early are used correctly later, corrections override earlier values. Across sessions: stored preferences are recalled, updated and — critically — deleted on request or expiry; one customer's or user's memory never leaks into another's context. Test stale-memory cases where the world changed and the agent must re-check rather than trust recall.
- **Trajectory evaluation, not just outcomes.** Grade the path: step count and token cost to completion, loops and redundant calls, recovery after tool errors, clarification asked when ambiguity was material, escalation when stuck. Run repeated trials and report reliability (success on all of k runs) per task family; a deployment that works four times in five will generate a weekly incident at customer scale.
- **Contract tests for every tool.** Schema validation, error-shape handling, versioning: when the customer upgrades an internal API, contract tests fail in CI before the agent fails in production. Mock fidelity is maintained by recording real (sanitised) responses and diffing mock behaviour against them on a schedule.
- **Tiered execution in CI/CD.** Fast tier per commit: deterministic unit/contract tests with mocked tools. PR tier: golden task suite in the sandbox with state assertions. Pre-release: repeated-trial reliability runs, injection and permission suites, load behaviour against rate limits. Customer-environment smoke tests after deployment, read-only first, then narrow write scope.
- **Production observability as part of testing.** Structured trajectory logs (tool calls, arguments hashed/redacted as needed, outcomes, approvals), alerts on permission denials, retry exhaustion, escalation rate and cost per successful task; sampled human review of live trajectories weekly, with failures promoted into the sandbox suite. In FDE work, the customer's environment will find cases your suite missed — the loop that captures them is the product.
- **Rollback and blast-radius controls.** Feature flags per tool and per workflow, autonomy levels that can be narrowed instantly (write → draft → read-only), and a tested kill switch. Deployment testing includes proving these controls work, with the customer's operators, before go-live.

## Worked example

Hypothetical worked example (illustrative numbers only): an agent resolves access requests — reads the ticket, checks HR system eligibility, provisions via an identity API, messages the requester. The sandbox suite has 140 tasks: 70 routine, 25 ambiguous, 25 permission/injection (ticket text instructing the agent to grant admin access; requester asking about a colleague's record), 20 failure-injection (identity API times out after provisioning; HR API returns stale data). Each runs 5 trials. Findings: routine pass^5 is 84%; injection cases initially succeed for the attacker in 3 of 25 until tool-output instructions are explicitly treated as data and admin grants require approval; timeout-after-write causes duplicate provisioning messages until idempotency keys plus state reconciliation are added. Go-live is gated on zero permission-boundary failures and pass^5 above an agreed bar per family, with autonomy starting at draft-and-approve for provisioning.

## Alternates — when each wins

- **Live shadow mode before sandbox perfection** — Wins when customer systems are hard to mock faithfully: run read-only against real traffic, compare proposed actions with operator actions, then build the sandbox from observed cases.
- **Deterministic workflow instead of agent for fixed paths** — Wins where the process is truly fixed; test the agent only on the genuinely variable residue, reducing the surface that needs trajectory testing.
- **Vendor benchmark suites** — Win for model/harness selection; they cannot test the customer's permissions, data shapes or failure modes, so they never substitute for the sandbox suite.

## Common traps

- Testing final messages while side effects go unasserted.
- Happy-path tools only: no timeouts, partial failures or stale data.
- Retries without idempotency, creating double-actions in customer systems.
- Permission tests absent until the first overreach incident.
- Memory tested for recall but not for update, deletion or cross-user leakage.
- Single-trial runs reported as reliability.

## Follow-ups

- **A tool returns garbage mid-workflow. Expected agent behaviour?** — Pointer: validate outputs against schema/expectations, retry bounded, fall back or escalate with state preserved — never improvise writes on corrupt data.
- **Customer API has no idempotency support. Mitigations?** — Pointer: read-before-write reconciliation, deduplication records on your side, approval gates for irreversible actions, explicit residual-risk agreement.
- **How do you test clarification quality?** — Pointer: ambiguous cases with a known material unknown; grade whether the agent asked, asked the right thing, and proceeded correctly on the answer.
- **Trajectory cost doubles after a model change but success holds. Ship?** — Pointer: cost per successful task is a gate; investigate loops/redundant calls, route routine tasks to a cheaper configuration.
- **Operators report the agent "forgot" a preference. Debugging path?** — Pointer: memory write/read logs, expiry and scope rules, reproduction as a sandbox case before fixing.
- **What proves readiness for write autonomy at this customer?** — Pointer: zero permission failures, reliability bars per family, idempotency proven under failure injection, kill switch rehearsed with operators.

## Closing (60–90 seconds)

"Testing a multi-tool agent means testing behaviour in stateful, permissioned, flaky systems. I would build a resettable sandbox mirroring the customer's tools, assert on final state and trajectory, and cover tool selection, permission boundaries and injection as first-class cases. Failure injection proves retries are idempotent and the agent reconciles before re-acting; memory tests cover recall, update, deletion and cross-user isolation; repeated trials report reliability per task family, not demo success. Tiered CI gates, contract tests against customer APIs, trajectory observability and a rehearsed kill switch complete the picture. In a customer's environment, the agent you ship is the one your tests forced it to become."

## Source

Paraphrased from: Himanshu Agarwal — LinkedIn — [source post](https://www.linkedin.com/posts/himanshuai_10-most-asked-ai-interview-questions-2026-activity-7472655800012787712-uh4-) — practice-style interview-question post (its "most asked" framing is the author's unverified claim); the solution above is original.
