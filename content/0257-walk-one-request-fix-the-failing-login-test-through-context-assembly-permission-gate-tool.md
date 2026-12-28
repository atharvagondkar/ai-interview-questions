---
title: 'Walk one request — ''fix the failing login test'' — through context assembly, permission gate, tool execution and verification. Where does each failure mode get caught?'
group: AI Engineering
order: 257
---
# Walk one request — 'fix the failing login test' — through context assembly, permission gate, tool execution and verification. Where does each failure mode get caught?

> Category: Agents / harness trace · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Walk a single request — 'fix the failing login test' — through your coding agent's harness: context assembly, model proposal, permission gate, tool execution, observation, verification and human review. At each stage, name what can go wrong and the mechanism that catches it. Include budgets, stopping conditions and what gets persisted for audit and debugging.

## Angle

The trace is the unit of harness engineering: every failure localises to a stage and every control belongs to one stage. Strong answers mark untrusted context as data, gate guarded paths, verify by mechanism rather than model self-report, and bound the loop with a trace-level budget.

## Model solution — key points

- Context assembly: deterministic, budgeted assembler loads instruction file, task, failing-test output and exact-search code; untrusted spans (issue/PR comments, web, MCP output) marked as data not instructions; assembler versioned so traces reproduce. Failure caught here: wrong/stale code, injection entry, context overflow.
- Proposal + permission gate: structured tool calls evaluated against allow/ask/deny rules, sandbox boundary and remaining budget before execution; denials return as observations with the deciding layer logged. Failure caught: credential reads, guarded-path edits, destructive commands.
- Tool execution: schema-validated contracts, shell inside the sandbox, file edits as diffs, timeouts, output truncation with pointers to full logs, idempotent side effects where possible. Failure caught: runaway processes, silent writes, half-seen error messages.
- Verification: run the target test, affected suite, linters/type checks via hooks; diff-scope check flags test files edited to pass. Failure re-enters the loop as observation, bounded by retry budget. Failure caught: regressions, test-gaming, confident wrongness.
- Human review + commit: diff plus verification evidence, sized by blast radius; ambiguous contract calls escalate here. Trace persisted — context/policy versions, proposals, gate decisions, tool outputs, verification verdicts, cost — for audit, debugging and eval data.
- Budgets and stopping: turn/token/cost/wall-clock budget at trace level (sub-agents spend from it), stop on verified success, budget exhaustion with clean handoff, repeated-identical-failure detection, or human stop — never silent looping.

## Diagram

```text
Context assembly (budgeted, untrusted marked)
        |
        v
Model proposes tool calls
        |
        v
Permission gate: allow / ask / deny
        |
        v
Tool execution in sandbox
        |
        v
Verification: tests, hooks, diagnostics
        |
        v
Human review + commit + trace record
```

## Worked example

Hypothetical worked example (illustrative numbers only). Assembly loads the instruction file, login test and failure output (session cookie missing Secure flag) and exact-search hits for the session module — 18k tokens, linked issue comment marked untrusted. Reads auto-allow; the session-module edit lands as a diff inside the workspace. Verification: login test passes, auth suite fails twice on a fixture asserting the old cookie string. The harness surfaces the fork — fixture wrong or contract broken — and because test files are a guarded path class, the proposed fixture edit escalates to ask with both diffs and verification evidence. Human approves. Total: 6 turns, 61k tokens, one approval, zero secrets touched, and a trace answering 'why was this fixture changed?' months later.

The quantitative spine to state out loud is:

$$\text{trace cost}=\sum_{\text{turns}}(\text{tokens}+\text{tool time})\qquad\text{stop}\iff\text{verified}\ \lor\ \text{budget exhausted}\ \lor\ \text{human stops}$$

'Verified' is a mechanism's verdict (tests/hooks), not the model's claim; otherwise the loop stops when the model feels done and retries are unbounded.

## Alternates

- Model self-verification: fast, no test infrastructure, confident wrongness invisible. Prototypes only.
- Human verifies everything: maximum judgement, review bottleneck and rubber-stamping at volume; reserve for high blast radius.
- LLM-judge verification: semantic checks tests cannot express, but costly and injectable; complement, never replacement.

## Traps

- Untrusted content assembled as instructions — the injection entry point.
- Running only the target test, missing suite regressions and test-gaming.
- Retry loops without trace-level budgets ('almost done' forever).
- Silent tool-output truncation; model reasons over half an error.
- No persisted trace: run cannot be audited or turned into eval data.

## Follow-ups

**1. What is excluded from context, deliberately?**
Secrets, unrelated history, unmarked untrusted content; segments budgeted with an overflow policy and versioned assembly.

**2. How do sub-agents fit the trace?**
Child traces with scoped context/tools/budgets drawn from the parent; verification evidence merges into the parent record.

**3. Flaky test in verification — now what?**
Quarantine/flake detection, rerun policy with cost bound, and escalation with evidence rather than infinite retry or silent pass.

**4. Where does cost control bite?**
Trace budget with per-stage accounting; compaction and model routing decisions logged as trace events.

**5. How does the trace become eval data?**
Stage-labelled failures from persisted traces become regression cases for harness changes; replay with new policy/context versions.

**6. What if there are no tests?**
Verification degrades honestly: diagnostics, diff-scope checks, human review sized up — and building the first tests becomes part of the task, stated in the trace.

## Closing

I would build the trace first and the features second: budgeted assembly with untrusted marking, a real permission gate, sandboxed execution, mechanism verification and a persisted record — because an agent you cannot trace is an agent you cannot debug, secure or improve.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source: Shailesh Zope, Claude Code single-request trace — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
- Source: Christopher Biddle, build-your-own harness, worked fix-the-test session — https://www.linkedin.com/posts/christopherbiddle_harness-engineering-build-the-runtime-that-activity-7506675480583008256-J-Sx
