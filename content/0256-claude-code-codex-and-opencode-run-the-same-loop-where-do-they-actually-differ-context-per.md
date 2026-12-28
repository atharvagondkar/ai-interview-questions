---
title: 'Claude Code, Codex and OpenCode run the same loop. Where do they actually differ — context, permissions, isolation — and what would you standardise vs keep proprietary if building a competitor?'
group: AI Product Manager
order: 256
---
# Claude Code, Codex and OpenCode run the same loop. Where do they actually differ — context, permissions, isolation — and what would you standardise vs keep proprietary if building a competitor?

> Category: Agents / product strategy · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Claude Code, Codex and OpenCode all run a think-act-observe loop over similar tools. A reported 11-agent study finds convergence: own loops instead of frameworks, ripgrep/glob instead of vector code search, Markdown instructions, SKILL.md skills, MCP, hooks, and hard rules migrating from prompts into enforced settings. Where do these products actually differ — context, permissions, isolation, verification, cost — and if you were building a competitor, what would you standardise or interoperate on, and what would you keep proprietary?

## Angle

Sort every feature into converged (match or interoperate), contested (choose where to compete) and noise. Flag the study counts as LinkedIn-reported until verified against the primary paper. Differentiation must be a measured outcome gap with a copy-time estimate, not a feature list.

## Model solution — key points

- Converged anatomy: own agent loop, exact file search, Markdown instruction files, skills, MCP tool integration, hooks, settings-enforced hard rules, sub-agent delegation, session persistence. Absence of any is a parity gap with a deal-blocking date, not a philosophy.
- Real differences live in contested layers: sandbox/approval defaults and escalation semantics, context assembly and compaction quality, verification depth (tests/hooks/diagnostics/review), cost per successful task, enterprise governance (managed policy, audit reconstruction), model quality and distribution.
- Standardise/interoperate on user-owned assets: skills format, instruction files, MCP servers. Supporting common formats imports the ecosystem's work; proprietary formats for converged layers tax adoption for no moat.
- Keep proprietary only where a measured gap lives: policy/governance, evals and failure taxonomy, context economics, verification. State the evidence and the condition that expires each proprietary claim.
- Build-vs-borrow follows the same sorting: borrow commoditised plumbing (MCP clients, sandbox primitives, model APIs), own the loop and the evidence (traces, evals), because control flow and failure localisation are where reliability lives.
- Mine competitors' changelogs: a behaviour migrating from prompt to settings/hooks signals a learned failure mode — a free failure database.

## Diagram

```text
Converged: loop, search, skills, MCP, hooks
        |
        v
Interoperate: user assets import cleanly
        |
        v
Contested: isolation, context, verification, cost
        |
        v
Evidence: bake-off + red-team suite
        |
        v
Roadmap: parity tax vs moat investment
```

## Worked example

Hypothetical worked example (illustrative numbers only). A challenger for regulated industries audits incumbents: parity gaps in hooks and skills support (checklist items for enterprise evaluators, roughly three engineer-weeks each) get funded immediately. Their contested layer is governance — managed policy repo config cannot widen, plus run reconstruction. In a 60-task bake-off, success is within 2 points of the best incumbent, but their policy layer blocks 11 of 12 widening attacks versus 4 of 12 for a prompt-and-settings baseline. They kill a planned proprietary skills format — convergence says the ecosystem format is the asset — and date the moat: if incumbents ship equal managed policy, pricing changes. Convergence analysis killed a feature and priced a moat.

The quantitative spine to state out loud is:

$$\text{moat}=\frac{\text{measured outcome gap}}{\text{time for competitors to copy}}\qquad\text{parity}=\text{fixed tax, funded first}$$

Judge differentiation by how long a measured gap survives copying. A feature copied in one release cycle was never a moat, however it demoed; parity work is budgeted as a tax, never marketed as differentiation.

## Alternates

- Fast follower matching everything: no parity gaps, no reason to switch, always a release behind.
- Proprietary end-to-end stack: coherent control, but users' skills/configs stranded and adoption taxed; needs distribution power.
- Framework/SDK-based product: fastest prototype, reliability ceiling where the framework owns loop and state.

## Traps

- Citing the 11-agent study's counts (skills 9/11, MCP 8/11) as verified fact without the primary paper.
- Treating convergence as permission to stop differentiating — parity is the entry ticket.
- Copying an autonomy default without the sandbox and eval maturity behind it.
- Claiming moat from feature novelty instead of measured gap over copy time.

## Follow-ups

**1. What is your first parity audit?**
Converged-layer checklist against primary docs and hands-on trials, each gap dated and sized; evaluator checklists from real deals prioritise the order.

**2. When do you write your own loop vs adopt an SDK?**
Prototype on the SDK; own the loop when state inspection, pause/resume and failure localisation become the reliability bottleneck — the point production agents reportedly reached.

**3. How do you prove a differentiator?**
Bake-off on representative tasks plus red-team suite, cost per successful task, refreshed when competitors ship.

**4. Pricing implication of convergence?**
Charge for contested-layer outcomes (governance, verified success, cost saved), not for converged features users expect free.

**5. What would make you abandon your wedge?**
Pre-committed evidence: incumbents matching red-team results, gap closing in bake-offs, or buyers ranking the layer below parity items.

**6. How do you handle model dependence?**
Harness portability across models as a feature: same policy/evals/traces, model swapped per task economics; disclose harness in every benchmark claim.

## Closing

I would interoperate aggressively on everything users bring with them, fund parity as a tax, and contest two layers where I can prove a measured gap — with the expiry condition for each moat claim written down before launch.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source: Sairam Sundaresan, 11-agent harness anatomy (counts LinkedIn-reported, verify primary) — https://www.linkedin.com/posts/sairam-sundaresan_harness-engineering-activity-7532764106186117120-82wx
- Source: Prasad Rao, six-component harness, Claude Code/Codex exemplars — https://www.linkedin.com/posts/kprasadrao_agenticai-aiagents-aiengineering-activity-7535715257445437440-JJrV
- Source: Sarveshwaran Rajagopal, seed six-component post — https://lnkd.in/p/dPgjRdrr
