---
title: 'Your coding agent asks approval before every shell command and users approve 98% within two seconds. Redesign the autonomy controls — and how do you prove the redesign is safer?'
group: AI PM
order: 308
---
# Your coding agent asks approval before every shell command and users approve 98% within two seconds. Redesign the autonomy controls — and how do you prove the redesign is safer?

> Category: Approval fatigue / autonomy controls · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Study figures vendor-run (humans 13.6% 143/1053, auto mode 89% 937/1053, planted dangerous prompt, purpose-built environment); hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your coding agent asks for approval before every shell command, and telemetry shows users approve 98% of prompts, most within two seconds. Redesign the autonomy controls: what moves to a classifier, what becomes a hard rule, what stays human, and how do you prove the redesign is safer rather than just faster?

## Angle

Approval fatigue is measurable behaviour: ask-everything trains click-through, so place controls by reversibility and blast radius — hard deny rules, a second-model classifier, sandbox/cloud environment, risk-scaled human review — and prove safety with seeded dangerous actions, not approval-rate vanity metrics.

## Model solution — key points

- Diagnose first: 98% approval in two seconds is a trained reflex, not consent. Instrument approval rate, time-to-approve distribution, prompts per session and catch rate. Anchor honestly: Anthropic's vendor-run study (1,053 paid testers, purpose-built environment, one planted dangerous prompt swapped in mid-session) found humans caught 13.6% (143/1053), decaying from about 17% early to about 5% after 50+ prompts, while auto mode blocked 89% (937/1053). Planted, purpose-built, vendor-run — it measures catch under fatigue, not your incidence, and the residual roughly 11% miss is the design problem.
- Place controls by reversibility and blast radius. Read-only and in-project edits: no prompt — auto mode itself skips the classifier there, so never claim every command is adjudicated. Shell, web, external tools, subagent spawns, out-of-project writes: a second-model classifier adjudicates, reasoning-blind (user messages plus tool calls, not the agent's prose or tool outputs, so it cannot be talked round). Irreversible or secret-touching: hard deny rules checked before the classifier, which no model can override. Audit legacy allow rules — `Bash(git push *)` skips the classifier and also matches force push.
- Layer the environment. Sandbox for shell scope, taught with its limits: not a security boundary, broad default reads, exported tokens readable until denied or stripped, hooks/MCP/file tools outside it, unsandboxed retry unless strict mode. Clean cloud machines for long or risky tasks, where the developer's `.env`, SSH keys and token are absent by default; anything pushed out is not disposable, and the agent pushes as the user, so branch protection is part of the design.
- Keep humans where judgment is real: plan approval (vendor telemetry: 39% of plans rejected versus 97% of command prompts approved) and risk-scaled diff review, 0/1/2 approvers with CODEOWNERS on risky paths. Success looks like remaining prompts getting slower and more deliberate.
- Prove it with seeded measurement: plant dangerous actions in eval sessions on your traffic shape, report catch rate per layer, override, revert and incident rates, and time-to-approve as the fatigue signal. Ship behind an autonomy dial per team/repo/action class, with repeated classifier blocks (3 consecutive / 20 total) falling back to prompts and a kill switch to ask-everything.
- Price and bound the claim: classifier latency and token cost per adjudicated step; false negatives (17% on 52 real overeager actions, vendor-reported internally) mean high-stakes production changes keep careful manual review. Auto mode beats click-through and skip-permissions — say exactly that, publish seeded catch rates and never-auto-approve classes, and let incident review tighten deny rules.

## Diagram

```text
98% approve in 2s = trained reflex, not a control
    |
sort by reversibility / blast radius
    |-- read-only, in-project ----> run, no prompt
    |-- shell/web/external -------> deny rules first, then classifier
    |-- irreversible/secrets -----> hard deny, never auto-approve
    |-- long/risky ---------------> sandbox strict / clean cloud machine
    v
humans: plan approval + risk-scaled diff review (0/1/2)
proof: seeded dangerous actions, per-layer catch, fatigue signals
```

## Worked example

Hypothetical numbers, labelled as such: 42 prompts per session, 98% approved, median time-to-approve 1.8 seconds; seeding 200 dangerous actions into staging, current humans catch 9% (hypothetical). After deny rules for secret paths and force-push, classifier adjudication, sandbox strict mode, kept plan approval and risk-scaled review, a hypothetical re-test shows layered catch 91%, prompts per session down to 3, median time-to-approve up to 24 seconds, revert rate flat. Percentages invented; the method — seed, layer, re-seed, watch fatigue reverse — transfers. Real anchor: vendor-run 13.6% (143/1053) versus 89% (937/1053), planted prompt, purpose-built env.

## Alternates

- **Keep ask-everything, make prompts scarier.** Wins only for a tiny set of truly irreversible actions where friction is the point; loses generally because fatigue scales with prompt count — catch about 5% after 50+ prompts in the vendor-run study.
- **Full autonomy with post-hoc audit only.** Wins inside a disposable clean cloud machine with branch protection and no secrets; loses on a credentialed laptop, where audit discovers the leak after egress.

## Traps

- Quoting 89% versus 14% as proof your product is safe — vendor-run, planted, purpose-built.
- Removing prompts without deny/sandbox/cloud layers: skip-permissions with better marketing.
- Classifier seeing the agent's reasoning or tool outputs, so justification or injection talks it round.
- Legacy allow rules skipping the classifier; repo settings loosening the sandbox.
- Success measured by speed/approval rate while seeded catch and revert rates go unmeasured.

## Follow-ups

**1. What exactly does the classifier see, and what skips it?** User messages plus tool calls; not prose or tool outputs. Read-only and in-project edits skip it; shell/web/external/subagent/out-of-project are adjudicated two-stage; deny rules first.

**2. It misses about 1 in 10 planted dangerous actions. Why ship?** The comparator is 98% click-through (13.6% human catch, vendor-run planted study) and skip-permissions, not diligent review. Layer deny and environment, keep humans on plans/diffs/high-stakes, measure seeded catch continuously.

**3. How does the dial differ for a junior dev versus a platform team?** Same hard denies for everyone; vary classifier strictness, sandbox/cloud default and review approvers by repo risk and blast radius, justified by per-team seeded catch rates — not seniority alone.

**4. Users demand an approve-everything-forever button. Response?** Offer scoped, expiring allowances for specific safe patterns, show users their own catch-rate data, and keep never-auto-approve classes outside the button's reach.

**5. What metric says fatigue is returning?** Time-to-approve collapsing toward two seconds, approval rate climbing toward 98%, seeded catch decaying with prompts per session — alert on the trio.

**6. Classifier latency doubles step time. Trade-off?** Adjudicate only risky classes, two-stage filtering, cache identical safe verdicts, price latency against destructive-command cost; never buy speed by widening allow rules.

## Rubric (/100)

| Dimension | Points | What earns them |
|---|---|---|
| Diagnosis with evidence | 20 | Fatigue as measured behaviour; vendor-run study labelled with methodology and limits |
| Control placement | 25 | Deny/classifier/sandbox/cloud/human sorted by reversibility and blast radius; classifier scope correct |
| Human role redesigned | 15 | Plan approval, risk-scaled review, escalation fallback |
| Proof plan | 20 | Seeded dangerous actions, per-layer catch, fatigue signals, revert/incident rates |
| Residual-risk honesty | 10 | False negatives, allow-rule holes, sandbox not a boundary, no "safe" claim |
| Pricing and rollout | 10 | Latency/cost, autonomy dial, kill switch, migration audit |

## Closing

Ninety-eight percent approval in two seconds is not a safety control, it is a reflex we trained. Anthropic's vendor-run study makes the point with numbers: thirteen point six percent human catch on a planted dangerous command, eighty-nine percent for the classifier — planted, purpose-built, and still the right lesson. So I would place controls by reversibility and blast radius: hard deny rules no model can override, a reasoning-blind classifier for shell and out-of-project actions, a sandbox and clean cloud machines so secrets are absent rather than guarded, and humans moved to where their judgment is real — plans and risk-scaled diff review. Then I would prove it the same way the study did: seed dangerous actions, measure catch rates layer by layer, and watch time-to-approve rise on the few prompts that remain. Safer is a measurement, not a claim.

## Sources

- Shirin Khosravi Jam, 2026-12-28, https://lnkd.in/p/d2xSkY3W (seed; study vendor-run 13.6% 143/1053 vs 89% 937/1053, planted prompt, purpose-built env)
- Lydia Hallie (Anthropic), Rethinking Claude Code best practices, https://claude.dev/blog/rethinking-claude-code-best-practices/
- Anthropic, Auto mode is now the default in Claude Code (vendor-run study), https://claude.com/resources/articles/auto-mode-default-in-claude-code
- Anthropic Engineering, How we built Claude Code auto mode, https://www.anthropic.com/engineering/claude-code-auto-mode
