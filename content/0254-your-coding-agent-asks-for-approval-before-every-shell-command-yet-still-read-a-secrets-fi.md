---
title: 'Your coding agent asks for approval before every shell command, yet still read a secrets file. Which harness layer failed — permissions, approval policy, or sandbox — and how do you redesign each?'
group: AI Engineering
order: 254
---
# Your coding agent asks for approval before every shell command, yet still read a secrets file. Which harness layer failed — permissions, approval policy, or sandbox — and how do you redesign each?

> Category: Agents / harness security · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your coding agent is configured to ask for approval before every shell command, which the team cites as its safety story. A red-team exercise then reads a secrets file without triggering any prompt, and telemetry shows users approve 99% of prompts in under a second. Which harness layer failed — permission rules, approval policy, or sandbox — and how do you redesign each layer so the failure cannot recur?

## Angle

The strong answer refuses to pick one layer: all three were misassigned. Reads were auto-allowed or unmediated (permission rules), the boundary included the secrets path (sandbox), and approval volume had destroyed the human layer (approval policy). Separate boundary, asking and rules, then prove the block happens without a prompt.

## Model solution — key points

- Diagnose by layer: permission rules auto-allowed reads or pattern-matched shell commands that a scripting one-liner bypassed; the sandbox boundary included credential paths (workspace .env, home-directory keys) with ambient HOME/env; approval policy asked so often that approve rate and decision time prove rubber-stamping.
- Sandbox redesign: workspace-write boundary, credential paths read-denied at the kernel/container layer, synthetic HOME, cleared environment, network default-deny with egress allowlist as its own axis. Sandbox creation failure fails closed.
- Permission redesign: deny rules for credential patterns and guarded paths evaluated in harness code (hooks/rules enforce; instruction-file prose only requests), auto-allow routine in-boundary reads/tests/builds, ask only for irreversible or outward actions.
- Approval redesign: prompts carry exact command/diff/destination and scoped grant choices (once/session/pattern) with expiry; one-off escalation never persists silently; monitor approve rate, decision time and mode distribution as fatigue SLOs.
- Prove it: control suite covering credential reads (direct, symlink, scripting variants), egress, outside-workspace writes and injected instructions — blocked at boundary/rules without relying on a human saying no; re-run on every version bump.
- State non-boundaries honestly: file tools, MCP servers and browser tools need their own guards; a shell sandbox does not govern what it never sees.

## Diagram

```text
Model proposes action (assume hostile)
        |
        v
Permission rules: allow / ask / deny
        |
        v
Approval only for ask class
        |
        v
Sandbox boundary enforces reach
        |
        v
Audit + fatigue metrics
```

## Worked example

Hypothetical worked example (illustrative numbers only). Before: 214 approvals per user per week, 99.2% approved, 0.8s median decision, secrets file readable inside the boundary. After redesign: boundary excludes credential paths and network is off by default, deny rules cover credential patterns, approvals reserved for egress/push/delete/outside-workspace writes. Approvals fall to roughly 9 per user per week, approve rate 87%, median decision 6s — the prompt now carries information. The red-team secrets read is blocked at the boundary with no prompt shown, which is the acceptance test: safety must not depend on a tired human.

The quantitative spine to state out loud is:

$$\text{residual risk}\approx P(\text{bad proposal})\times P(\text{rule miss})\times P(\text{boundary miss})\times P(\text{approved}\mid\text{asked})$$

Fatigue drives the last term to 1 and a wide boundary drives the third to 1, leaving pattern matching alone. Layering only helps when each term is measurably below 1 and the layers fail independently.

## Alternates

- Ask before everything, but better prompts: still fatigues; boundary remains wide; secrets stay readable. Rejected as a security posture.
- Rules-only hardening (more deny patterns): portable but pattern matching loses to interpreters and path tricks; acceptable only without shell access.
- Full container/microVM per session: strongest boundary, heavier UX and cost; right answer for untrusted repos or regulated code.

## Traps

- Naming approval as the security boundary, or fixing only the prompt UX.
- Deny rules written as prompt prose ('never read .env') that injection talks around.
- One-off network/write escalation persisting into standing settings.
- Measuring prompts shown instead of approve rate and decision time.
- Forgetting egress: a read secrets file plus allowed network is exfiltration.

## Follow-ups

**1. How do you know approvals are working now?**
Approve rate materially below 100%, decision times consistent with reading, denies reviewed, and red-team cases blocked without prompts.

**2. What if the secrets file must be readable for a legitimate task?**
Credential broker issuing short-lived scoped tokens; the agent gets capability, not the file. Exception via trusted-layer policy with owner and expiry.

**3. Where does prompt injection fit?**
It drives bad-proposal probability toward 1, which is why boundary and rules must assume hostile proposals.

**4. How do MCP tools change the picture?**
Each server is a capability grant evaluated at a gateway; repo config may disable servers, not add credentialed ones.

**5. What do you log?**
Action, deciding layer, rule/policy version, actor, outcome — enough to reconstruct the run and tune defaults from denials.

**6. Enterprise vs indie defaults?**
Same boundary architecture; enterprise adds managed policy users cannot widen, egress allowlists and audit export.

## Closing

I would stop selling approval volume as safety, redraw the boundary so secrets are unreachable, let rules carry routine decisions, and spend human attention only where judgement is genuinely needed — then prove it with a control suite that passes without anyone clicking no.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source: Orlando Agostinho, sandbox is not an approval — https://www.linkedin.com/posts/oagostinho_a-sandbox-is-not-an-approval-one-sets-the-activity-7504821309399441408-XKFq
- Source: Shailesh Zope, Claude Code trace (.env deny rule, hooks vs prose) — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
