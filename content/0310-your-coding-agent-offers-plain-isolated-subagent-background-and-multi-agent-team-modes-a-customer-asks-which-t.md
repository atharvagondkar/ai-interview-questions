---
title: 'Your coding agent offers plain, isolated-subagent, background and multi-agent team modes. A customer asks which to use for a large refactor — how do you answer, price it, and prove the expensive mode earned its cost?'
group: AI PM
order: 310
---
# Your coding agent offers plain, isolated-subagent, background and multi-agent team modes. A customer asks which to use for a large refactor — how do you answer, price it, and prove the expensive mode earned its cost?

> Category: Sub-agent mode selection / pricing · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: /boost, /swarm and /teamwork are real first-party Antigravity commands per primary Google docs, with a plan discrepancy (current docs: /swarm all plans; older posts: Pro/Ultra preview — date-stamp either). Compose is not a command; it is author framing. Claude Code Agent Teams are experimental and disabled by default, with no worktree isolation for teammates. Codex worktrees start in detached HEAD, not on a clean branch, and Automations / review queue are now documented as Scheduled tasks with a Scheduled inbox. A separate reviewer is a blind-spot rationale, not a guarantee. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your coding agent offers plain single-agent, isolated background subagent, adversarial, and multi-agent team modes. A customer asks which mode to use for a large refactor across many files. How do you answer, how do you price the modes, and how do you prove the expensive mode earned its cost?

## Angle

match topology to problem shape — depth, breadth, duration, isolation, recurrence — price the coordination tax honestly, and prove value with cost per accepted diff against the one-strong-agent baseline, because more agents is not the upgrade

## Model solution — key points

- Start from problem shape, not mode names. A large refactor is usually three shapes at once: a tightly coupled core where one wrong assumption poisons everything (depth), many mechanically divisible file-level changes (breadth), and verification that must not share the author's blind spots. Map each workstream separately: depth to adversarial challenge rounds or max effort plus a fresh-context reviewer, breadth to a swarm/team/fan-out with a dedicated verifier, and anything long-horizon or multi-milestone to a gated team with a scoping interview and acceptance criteria. A single mode answer for the whole refactor is the first trap.
- Teach the crosswalk with semantics, not slogans. Plain isolated subagent: fresh context, summary return, parent checks the reply — cheap, but summaries lose detail. Antigravity /boost, /swarm and /teamwork are real documented commands (challenge rounds; coordinator plus named workers plus verifier on a shared board; Sentinel/Orchestrator with milestone gates and exclusive file ownership) — with a plan discrepancy to date-stamp: current docs say /swarm on all plans, older posts say Pro/Ultra preview. Claude Code Agent Teams: peer teammates, direct messaging, shared task list, but experimental, off by default, and no worktree isolation, so files must be partitioned manually. Codex: subagent fan-out plus detached-HEAD worktree chats plus Scheduled tasks landing in a Scheduled inbox — isolation and human review as the centre. Compose is not a command; it is framing for building your own orchestration, available on all three to different degrees.
- Name when the expensive mode loses. Parallel writers without filesystem isolation create merge and overwrite risk; summary-returning subagents create a telephone game; teammates from the same model share correlated errors, so a separate reviewer is a blind-spot rationale, not a guarantee; and parallel output saturates the human review queue — approval capacity, not code production, becomes the constraint (small diffs and automated no's beat more agents). Sequential, same-file, dependency-heavy work is better in one strong session, and vendors say so themselves.
- Price it as cost per accepted diff, not cost per token or per run. Each independent context window multiplies tokens; coordination messages, verifier passes and rework after conflicts are part of the mode's price. Quote the customer three numbers per mode: expected wall-clock, token/plan cost multiplier versus one strong agent, and reviewer minutes per accepted diff. Plan tiers are part of pricing and they move — date-stamp every tier claim and never sell a preview feature as generally available.
- Prove it with a controlled comparison on the customer's own refactor shape: same task slice, one strong agent versus the recommended mode mix, scored on accepted-diff rate, test pass without weakening, merge/conflict rate, orphaned or duplicate task rate, wall-clock, total token cost and reviewer minutes. Pre-register the bar the expensive mode must clear (for example, wall-clock saved must exceed the token multiplier at the customer's loaded reviewer rate) and publish the result either way.
- Give the customer a decision rule they can reuse: coupling high and verifiability low, stay single-agent with adversarial review; divisible with independent files and strong tests, fan out with a verifier; multi-milestone with acceptance criteria, gated team; parallel edits on one repo, worktrees or exclusive ownership first, agents second; recurring checks, scheduled tasks into a review inbox. The rule, with the table behind it, is the product — the mode names will change again.
- Close the sale honestly: state maturity (experimental flags, preview tiers, renamed features — Codex Automations are now Scheduled tasks), state the residual risks (correlated reviewers, review saturation), and offer the cheap mode first with an upgrade trigger measured on their workload. Trust is the pricing strategy.

## Diagram

```text
Problem shape?
  depth (coupled core) -> challenge rounds / max effort + fresh reviewer
  breadth (divisible)  -> swarm/team/fan-out + verifier
  duration (milestone) -> gated team, interview + acceptance gates
  isolation (parallel) -> worktrees (detached HEAD) / exclusive ownership
  recurrence           -> Scheduled tasks -> Scheduled inbox
Price = cost per accepted diff; Prove = same slice vs one strong agent
```

## Worked example

Hypothetical worked example (illustrative numbers only): a refactor touches 120 files; hypothetical baseline one strong agent takes 9 hours wall-clock, 1.0x token cost, 14 accepted diffs, 95 reviewer minutes. Hypothetical swarm-style split (4 workers plus verifier, partitioned files) takes 3.5 hours, 3.8x token cost, 15 accepted diffs, 130 reviewer minutes, 2 merge conflicts. Cost per accepted diff rises, wall-clock falls 61% (hypothetical): the expensive mode earns its cost only if the customer's deadline value exceeds the extra tokens plus 35 reviewer minutes. The transferable part is the accounting — accepted diffs and reviewer minutes in the denominator — not the invented percentages. Vendor facts used above are primary-documented (Antigravity modes, Agent Teams experimental with no worktree isolation, Codex detached-HEAD worktrees and Scheduled tasks/inbox); tier claims carry the /swarm plan discrepancy and must be date-stamped.

## Alternates

- **Always recommend the biggest team mode; parallelism is the future.** Wins only for cleanly divisible, well-tested, file-partitioned work with spare reviewer capacity; loses on coupled refactors, where coordination tax, correlated errors and review saturation make it slower per accepted diff.
- **Never recommend team modes; one strong agent plus review is enough.** Wins for depth-shaped problems and small teams; loses on broad mechanical migrations and competing-hypothesis debugging, where parallel exploration with a verifier genuinely compresses wall-clock.

## Traps

- Selling mode names instead of semantics: same-name modes differ across vendors in isolation, messaging and filesystem guarantees.
- Claiming /swarm tier or /teamwork availability as timeless fact — current docs and older posts disagree on /swarm (all plans vs Pro/Ultra preview); date-stamp it.
- Promising a separate reviewer eliminates blind spots: fresh context removes anchoring, same-model reviewers still share correlated errors; pair with tests and evidence.
- Pricing per token or per run while ignoring verifier passes, coordination messages, conflict rework and reviewer minutes per accepted diff.
- Recommending parallel team mode for tightly coupled same-file work with no worktree isolation — merge/overwrite risk and review-queue saturation eat the gain.

## Follow-ups

**1. The customer says a competitor's team mode is simply faster. Your response?** Faster at producing diffs is not faster at accepted diffs. Ask for their denominator: accepted-diff rate, conflict rate, reviewer minutes. Offer the controlled comparison on the customer's refactor slice and let cost per accepted diff decide; concede wall-clock where it is real.

**2. How do you price an experimental mode like Agent Teams?** Label maturity in the contract: experimental, off by default, known limitations in resumption/task coordination/shutdown, no worktree isolation. Price it as an opt-in accelerator with a fallback to subagents, never as the committed baseline for a deadline.

**3. When is one strong agent with max reasoning the right answer?** Tightly coupled, low-verifiability, same-file work: challenge rounds or max effort plus a fresh-context reviewer. Vendors themselves reserve max for hard problems worked without you; breadth modes only pay when work divides cleanly.

**4. What metric tells you the team mode is saturating review?** Reviewer minutes per accepted diff climbing, queue age rising, rubber-stamp approvals (fast approvals, low catch on seeded faults), and diff size growing. The fix is smaller diffs and automated checks, not more agents.

**5. A vendor renames Automations to Scheduled tasks mid-contract. So what?** Documentation and training built on launch naming go stale and customers lose trust. Sell the capability (recurring background tasks into a review inbox) with dated surface names, and treat renames as a changelog obligation.

**6. How do you stop summary-return detail loss in subagent mode?** Result contracts: structured returns with evidence (commands run, outputs, files touched), pointers to artifacts instead of prose summaries, and parent spot-checks against requirements — the /boost orchestrator pattern.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---|---|
| Problem-shape diagnosis | 20 | Depth/breadth/duration/isolation/recurrence split, no single-mode answer |
| Crosswalk accuracy | 20 | /boost /swarm /teamwork real + plan discrepancy, compose is not a command, Agent Teams experimental/no worktree isolation, detached HEAD, Scheduled tasks/inbox |
| When expensive loses | 15 | Coordination tax, correlated errors, review saturation, same-file coupling |
| Pricing | 20 | Cost per accepted diff incl. coordination, verifier, rework, reviewer minutes; tiers date-stamped |
| Proof design | 15 | Controlled comparison, pre-registered bar, publish either way |
| Honest close | 10 | Maturity/residual risk stated, cheap mode first with upgrade trigger |

## Closing

I would not answer with a mode name; I would answer with a table. A large refactor is depth in the core, breadth at the edges, and verification that must not share the author's blind spots, so each workstream gets the topology that fits: adversarial challenge rounds or max effort with a fresh reviewer for the coupled core, a swarm or team with a dedicated verifier for divisible files, worktrees or exclusive ownership before parallel edits, and scheduled tasks into a review inbox for recurring checks. I would price every mode as cost per accepted diff, including coordination tokens, conflict rework and reviewer minutes, and date-stamp plan tiers because vendors move them. Then I would prove it on the customer's own slice against one strong agent, with the bar registered in advance. More agents is not the upgrade; the coordination and verification design is.

## Sources

- Sumeet Pannu, 2026-12-28, https://lnkd.in/p/d54V4ee2 (seed; vendor claims labelled, honesty labels above)
- Google Antigravity docs: https://antigravity.google/docs/boost/ , https://antigravity.google/docs/swarm/ , https://antigravity.google/docs/teamwork/ , https://antigravity.google/docs/subagents/
- Anthropic Claude Code docs: https://code.claude.com/docs/en/agent-teams , https://code.claude.com/docs/en/agents
- OpenAI Codex docs: https://learn.chatgpt.com/docs/agent-configuration/subagents , https://learn.chatgpt.com/codex/environments/git-worktrees , https://developers.openai.com/codex/app/automations
