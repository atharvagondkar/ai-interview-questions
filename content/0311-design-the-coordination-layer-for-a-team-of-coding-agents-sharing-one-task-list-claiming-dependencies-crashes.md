---
title: 'Design the coordination layer for a team of coding agents sharing one task list: claiming, dependencies, crashes and synthesis — and when would you refuse the team and use a supervisor instead?'
group: AI Engineering
order: 311
---
# Design the coordination layer for a team of coding agents sharing one task list: claiming, dependencies, crashes and synthesis — and when would you refuse the team and use a supervisor instead?

> Category: Agent Teams / shared task list design · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: /boost, /swarm and /teamwork are real first-party Antigravity commands per primary Google docs, with a plan discrepancy (current docs: /swarm all plans; older posts: Pro/Ultra preview — date-stamp either). Compose is not a command; it is author framing. Claude Code Agent Teams are experimental and disabled by default, with no worktree isolation for teammates. Codex worktrees start in detached HEAD, not on a clean branch, and Automations / review queue are now documented as Scheduled tasks with a Scheduled inbox. A separate reviewer is a blind-spot rationale, not a guarantee. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Design the coordination layer for a team of coding agents sharing one task list: how tasks are claimed, how dependencies unblock, what happens when a teammate crashes mid-task, how teammates communicate, and how the lead synthesises results. When would you refuse the team and use a supervisor with subagents instead?

## Angle

the task list is a state machine with leases, not a shared to-do doc: atomic claims, fencing, dependency unblocking, mailbox discipline, file isolation as a separate axis, and an eval that can refuse the team

## Model solution — key points

- Model the task list as a state machine with explicit transitions: pending, claimed, in-progress, blocked, done, failed, each transition timestamped with the actor. Tasks carry scope (files owned), acceptance check (test command or verifier), dependency edges (blocked-by), attempt count and result contract (structured return with evidence, not prose). The lead decomposes and owns decomposition quality; teammates self-claim the next unassigned, unblocked task — the documented Agent Teams shape, where the shared list exists for agents that have the Task tools and others coordinate by message.
- Claiming must be atomic: compare-and-swap on task version so exactly one teammate wins, losers re-read and claim elsewhere. A claim is a lease, not ownership: lease TTL set from the task-duration distribution, heartbeats extend it, expiry returns the task to pending with attempt count incremented. Fencing tokens (monotonic claim epoch) stop a revived stale claimant from overwriting the new owner's result — the classic lease bug. Cap attempts and escalate to the lead instead of infinite reclaim loops.
- Dependencies are a graph, scheduled by readiness: a task is claimable only when all blocked-by tasks are done; completing a task unblocks dependents atomically in the same transaction. Watch the critical path: stragglers on it idle the team, so the lead splits long pole tasks, reassigns, or accepts partial results with explicit degradation. Detect cycles at decomposition time, and orphaned tasks (blocked by a failed task with no fallback) as a first-class alarm, not a silent stall.
- Crashes and stalls: heartbeat loss expires the lease; the task returns to pending with its partial artifacts preserved (branch, diff, notes) so the next claimant resumes instead of restarting. Duplicate-work detection compares file scopes and result hashes; two teammates producing the same change is a claiming or decomposition bug to log, not merge luck. Shutdown is designed: lead drains or kills, teammates checkpoint, cleanup of task list and mailboxes is verified — experimental team modes document known limitations exactly here (resumption, task coordination, shutdown), so design for them.
- Communication discipline: direct teammate messaging helps competing-hypothesis debugging and cross-checking, but chatty coordination eats the parallelism gain and tokens. Compare substrates honestly: hub-spoke supervisor (all through the lead; auditable, bottlenecked, summaries lose detail), blackboard shared state (shared memory, optimistic locking, stale reads), public board with mentions (Antigravity /swarm: no private worker messages, idle members sleep at zero tokens, monitor posts only on silence), and mailbox plus task list (Agent Teams). Choose by coupling, auditability and contention; cap message volume per task and require evidence-bearing messages.
- File isolation is a separate axis from coordination, and the sharpest vendor difference: Agent Teams provide no worktree isolation for teammates, so partition files per teammate or add worktrees yourself; Codex worktree chats start in detached HEAD under a managed directory, branch created only when keeping work; Antigravity /teamwork uses exclusive file ownership in a dedicated project directory. Parallel writers on shared files without one of these is overwrite roulette, whatever the task list says. Verification rides on top: a verifier per few workers reading diffs and running tests, pinnable to a different model — a blind-spot rationale, not a guarantee, because same-model reviewers share correlated errors.
- Refuse the team when the eval says so: sequential or same-file dependency-heavy work, weak acceptance checks (nobody can tell done from plausible), small tasks where coordination tax exceeds parallelism, or reviewer capacity already saturated. Prove the choice: same task set via supervisor hub-spoke versus shared-task-list team, compared on success rate, cost, wall-clock, conflict rate, duplicate/orphaned rate and coordination tokens. The team is a tool with a measured operating envelope, not an identity.

## Diagram

```text
pending --CAS claim--> claimed --heartbeat--> in-progress --> done/failed
   ^                      | lease expiry (fencing epoch++)      |
   +---- requeue ---------+                                      v
blocked --unblock (same txn)--> pending              dependents ready
Isolation axis: partition | worktrees (detached HEAD) | exclusive ownership
Verifier + lead synthesis; refuse team when eval vs supervisor loses
```

## Worked example

Hypothetical worked example (illustrative numbers only): 24 tasks, 4 teammates, hypothetical median task 6 minutes, lease TTL 4 minutes with 30-second heartbeats. One teammate crashes mid-claim; its lease expires, the task returns to pending with partial diff preserved, another teammate reclaims with a higher fencing epoch, and the crashed agent's late write is rejected by epoch check. Hypothetical outcome: team wall-clock 41 minutes versus supervisor 68, token cost 2.9x, 1 duplicate claim prevented by compare-and-swap, 0 orphaned tasks. Numbers invented; the mechanisms (atomic claim, lease plus fencing, dependency unblocking, crash recovery, isolation axis) are the transferable design. Vendor facts are primary-documented: Agent Teams experimental and off by default with no worktree isolation, /swarm public board with verifier, Codex detached-HEAD worktrees.

## Alternates

- **Supervisor hub-spoke with isolated subagents only.** Wins for auditable, loosely coupled delegation and small task counts, and when summary returns suffice; loses for competing-hypothesis debugging and peer cross-checking, where lead bottleneck and detail loss dominate.
- **Blackboard shared state instead of a task list.** Wins when agents build on one evolving artifact and reads dominate; loses when work must be claimed exactly once with dependencies and crash recovery, where leases and fencing on a task state machine are the right primitive.

## Traps

- Treating the shared task list as a shared document agents edit politely — without atomic compare-and-swap claiming, two teammates take one task.
- Leases without fencing tokens: a stalled claimant revives after expiry and overwrites the new owner's result.
- Assuming team mode implies filesystem isolation: Agent Teams teammates share the workspace with no worktree isolation; partition files or add worktrees.
- Unbounded teammate messaging: coordination chatter consumes the parallelism gain and the token budget; cap it and require evidence.
- No refusal criteria: running a team on sequential, same-file, unverifiable work because teams are fashionable, with no supervisor comparison eval.

## Follow-ups

**1. How do you set lease TTL without killing slow-but-alive tasks?** From the task-duration distribution plus heartbeats: TTL covers heartbeat gaps, not whole tasks; progress signals (tool calls, commits) extend the lease; expiry requeues with partial artifacts and a higher fencing epoch.

**2. Two teammates claim the same task simultaneously. Exactly what happens?** Compare-and-swap on task version: one claim commits, the other fails, re-reads the list and claims the next unblocked task. Log the contention rate; high contention means decomposition granularity is wrong.

**3. A blocked-by task fails permanently. Unblock strategy?** Attempt caps, then lead decision: split the failed task, substitute a fallback, or mark dependents degraded with explicit acceptance change. Orphaned tasks alarm immediately; silent stalls are the failure to design out.

**4. Mailbox, board, blackboard or hub-spoke — pick one and defend it.** By coupling and auditability: hub-spoke for auditable delegation, public board for peer cross-checking with zero-token idle, blackboard for shared evolving state with locking, mailbox plus task list for direct hypothesis challenge. State what each loses.

**5. How do you measure coordination tax?** Coordination tokens and messages per accepted task, claim contention rate, duplicate/orphaned rate, idle time waiting on dependencies, and cost per accepted diff versus the supervisor baseline on the same eval.

**6. Teammates converge quickly on one wrong hypothesis. Mitigation?** Correlated same-model errors: assign explicitly competing hypotheses, pin the verifier to a different model where supported, require test evidence per claim, and let the lead force a dissent round. Separate reviewer is a rationale, not a guarantee.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---|---|
| State machine + contracts | 15 | Transitions, scope, acceptance check, evidence-bearing returns |
| Claiming/leases/fencing | 25 | Atomic CAS, TTL from duration distribution, heartbeats, stale-claimant rejection |
| Dependencies/crashes | 20 | Unblocking txn, critical path, orphans, attempt caps, artifact-preserving requeue |
| Substrate choice | 15 | Mailbox/board/blackboard/hub-spoke by coupling, auditability, contention; message caps |
| Isolation + verification | 15 | No worktree isolation in Agent Teams, detached HEAD, verifier, blind-spot rationale not guarantee |
| Refusal + eval | 10 | Supervisor comparison, coordination tax, explicit refusal criteria |

## Closing

I would design the task list as a state machine, not a shared document: pending, claimed, in-progress, blocked, done, failed, with file scope, acceptance check and dependency edges on every task. Claiming is atomic compare-and-swap, a claim is a lease with heartbeats, and fencing epochs stop a revived stale claimant overwriting the new owner. Completing a task unblocks dependents in the same transaction; crashes expire leases and requeue work with partial artifacts preserved; orphans and duplicates alarm instead of stalling silently. Messaging is capped and evidence-bearing, because chatty coordination eats the parallelism gain, and file isolation is its own axis — team modes do not all provide worktrees, so partition files or add them. Finally I would benchmark the team against a supervisor on the same eval, and refuse the team wherever sequential, same-file or unverifiable work makes coordination tax the main product.

## Sources

- Sumeet Pannu, 2026-12-28, https://lnkd.in/p/d54V4ee2 (seed; vendor claims labelled, honesty labels above)
- Google Antigravity docs: https://antigravity.google/docs/boost/ , https://antigravity.google/docs/swarm/ , https://antigravity.google/docs/teamwork/ , https://antigravity.google/docs/subagents/
- Anthropic Claude Code docs: https://code.claude.com/docs/en/agent-teams , https://code.claude.com/docs/en/agents
- OpenAI Codex docs: https://learn.chatgpt.com/docs/agent-configuration/subagents , https://learn.chatgpt.com/codex/environments/git-worktrees , https://developers.openai.com/codex/app/automations
