---
title: 'A tool takes 20 minutes: MCP Tasks versus a synchronous tool call — decide, and design progress, cancellation and retries'
group: AI Engineering
order: 278
---
# A tool takes 20 minutes: MCP Tasks versus a synchronous tool call — decide, and design progress, cancellation and retries

> Category: MCP Tasks / async tool design · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; beta/stable/GA status and roadmap caveats are stated in the solution.

## Prompt

One of your MCP tools runs a 20-minute analysis. Today it is a synchronous tool call that blocks the agent turn, times out in some hosts, and restarts from zero on failure. MCP Tasks (beta extension at project level, GA inside Claude) lets the server return a task handle that the client polls, updates and cancels. Decide when Tasks is the right answer versus keeping the synchronous call (or splitting the tool), and design the full lifecycle: progress semantics, input-required states, cancellation that actually stops spend, retries without duplicate side effects, result delivery, and how you price and cap background work.

## Angle

async is a product and cost decision, not just a timeout fix: progress must mean something, cancel must stop spend, retries must be idempotent

## Model solution — key points

- Decision rule first: synchronous wins for seconds-scale, interactive, cheap-to-retry work where the user is waiting on the answer in-turn. Tasks wins when runtime exceeds host timeouts, the user should be free to leave, work is expensive enough to need progress/cancel, or completion should notify later. Between them, consider splitting the tool into a fast synchronous plan/estimate step plus an async execution step.
- Status precision: Tasks is a beta extension (SEP-2663) heading toward core, GA inside Claude since 2026-11-24. Design behind a capability check: hosts without Tasks get a degraded path (queued job with a status tool, or a clear refusal), never a silent 20-minute block.
- Lifecycle design: tools/call returns a task handle immediately; client polls tasks/get with backoff (or push where available), tasks/update supplies input, tasks/cancel requests cancellation. States are explicit — working, input-required, completed, failed, cancelled — with a TTL on retained results and a durable task record that survives server restarts.
- Progress semantics: report stage and fraction only where they are honest (rows processed, stages complete), plus elapsed time and spend-to-date. Fake progress bars destroy trust; an honest 'stage 2 of 4, 6 minutes elapsed, ~$0.40 spent' beats a smooth lie. Progress is also a cost signal the user can act on.
- Input-required without blocking: mid-task questions go through elicitation (core, delivered via Multi Round-Trip Requests) surfaced as an input-required task state with a deadline; on timeout the task pauses or fails cleanly with partial results labelled, it does not hang forever holding resources.
- Cancellation that stops spend: cancel is a request the worker honours at checkpoints, releasing compute and downstream reservations; the response distinguishes cancel-accepted from actually-stopped, and billing stops at the checkpoint, not at the click. Test that cancelled tasks really stop consuming.
- Retries and idempotency: task creation carries an idempotency key so a retried tools/call returns the same task instead of launching a duplicate 20-minute job; internal step retries are checkpointed so failure resumes from the last durable stage; side-effecting steps record receipts before executing.
- Pricing and caps: charge per completed task or outcome with a pre-flight estimate, per-user/tenant concurrency and spend caps, and runaway-task kill switches. Metrics: completion rate, cancel rate and time-to-stop, cost per completed task, input-required rate, duplicate-launch rate (target zero).

## Diagram

```text
Synchronous estimate: scope, price, cap
        |
        v
Task handle -> background work, progress + spend-to-date
        |
        v
Input-required / cancel at checkpoints
        |
        v
Result + notification, priced per completed outcome
```

## Worked example

Hypothetical worked example (illustrative numbers only). The analysis tool averages 20 minutes and $1.10 of compute. Synchronous version: 18% of calls hit host timeouts, and half of those users retry, paying twice for one answer. Tasks version: tools/call returns a handle in 300ms with an estimate ('~20 min, ~$1.10, cap $1.50'); the client polls with backoff, progress shows stage and spend; 9% of users cancel after seeing stage-1 results, and cancellation stops spend within one checkpoint (~40 seconds), saving roughly $0.70 per cancelled task. Idempotency keys cut duplicate launches to zero across 50,000 tasks in the first month. Completion notification lands as a digest entry, not an interruption, unless the user opted into instant. Cost per completed task falls from $1.34 (with timeout retries) to $1.12, and the timeout failure class disappears entirely.

## Alternates

- **Split tool: synchronous estimate + async execute.** Wins when users need a fast in-turn decision point (cost, scope, confirmation) before committing to background work; the estimate step also feeds pricing consent.
- **Queue + status tool (pre-Tasks pattern).** Wins for maximum host compatibility today; loses standardised progress/cancel/input semantics and reinvents them per server.

## Traps

- Treating Tasks as GA everywhere because it is GA in one host; capability-check and degrade gracefully.
- Fake progress percentages that stall at 90% and teach users to ignore or distrust the surface.
- Cancellation that hides the spinner while compute and billing continue in the background.
- Retried task creation launching duplicate expensive jobs because there is no idempotency key.
- Input-required states with no deadline, holding resources while waiting for a user who left.

## Follow-ups

**1. When would you refuse Tasks and keep it synchronous?**
Short, interactive, cheap work where in-turn latency is the product; async overhead (polling, state, notification) costs more than it saves. Also when the host lacks Tasks support and no honest degraded path exists.

**2. Polling versus push for task updates?**
Poll with backoff and jitter today; push/webhooks are roadmap direction. Design the client state machine so transport can swap without changing task semantics.

**3. The user cancels, but a downstream vendor job keeps running. Who pays?**
Cancellation must propagate to downstream reservations; contract and architecture need cancel APIs or short leases. Billing honesty: disclose the checkpoint granularity up front.

**4. How do partial results work on failure or cancel?**
Checkpointed stage outputs returned labelled as partial with provenance; never silently present partial analysis as complete.

**5. What stops a prompt-injected agent from launching 1,000 tasks?**
Per-identity concurrency and spend caps enforced server-side, task creation authorised like any side-effecting tool, anomaly alerts, kill switch.

**6. How do you version the task contract while the extension is beta?**
Adapter layer over the wire format, capability negotiation, contract tests, and a migration path for in-flight tasks across versions.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Async decision rule + status honesty (beta vs GA-in-Claude) | 25 |
| Lifecycle: progress, input-required, cancellation stops spend | 25 |
| Idempotency, retries, partial results | 20 |
| Pricing, caps, duplicate-launch protection | 15 |
| Metrics + degraded path for unsupported hosts | 15 |

## Closing

Tasks is the right answer when work outlives the chat turn: twenty minutes, real spend, and a user who should be free to leave. The engineering is in the lifecycle, not the handle — honest progress tied to stages and spend, input-required states with deadlines, cancellation that verifiably stops compute and billing at checkpoints, idempotent creation so retries never launch duplicate jobs, and caps that make runaway background work impossible. Status honesty matters throughout: beta extension, GA in one host, capability-checked everywhere else with a graceful degraded path. Price per completed outcome, measure cost per completed task, and the async design pays for itself in vanished timeouts and cancelled-early savings. Instrument completion, cancellation, time-to-stop and cost per completed task from the first release, review the duplicate-launch rate weekly, and treat any task that cannot be cancelled or priced as a bug, not a feature.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Sydney Runkle, LinkedIn post 2026-12-28 (seed: Tasks for long-lived background work), verified against Tasks extension status (beta, SEP-2663; GA in Claude 2026-11-24) in the sweep dossier. No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dFbmWssC
