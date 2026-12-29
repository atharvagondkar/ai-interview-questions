---
title: 'MCP server or CLI tool? Your agent needs git, a database and an internal API — choose per tool on token cost, security and governance'
group: AI Engineering
order: 293
---

# MCP server or CLI tool? Your agent needs git, a database and an internal API — choose per tool on token cost, security and governance

> Category: Agents / MCP vs CLI · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled. In the Space, this solution stays hidden behind Reveal anyway.

## Prompt

Your coding/ops agent needs three capabilities: git operations, read queries against a production database, and an internal approvals API. For each, choose MCP server, CLI tool in a sandbox, or direct function tool — justifying on token/schema cost, security surface, auth/audit, discoverability across hosts, and governance. Include what you would measure after shipping to revisit the choice.

## Angle

MCP buys governed discoverability at schema-token cost; CLI buys mature zero-schema tools at ambient-authority risk

## Model solution — key points

- Decision variables per capability: audience (one agent vs many hosts/teams), risk (read vs write, blast radius), frequency, and whether the model already knows the interface (git CLI yes; internal API no).

- Git: CLI in a sandbox — model knows it, zero schema tokens, mature behaviour; constrain with filesystem allowlist, no network/credentials beyond scoped token, command allowlist for destructive ops, full command audit log.

- Database reads: MCP server (or function tool) with typed, parameterised, read-only query templates — never free SQL via CLI with ambient credentials; enforce row/tenant scoping server-side, cap result size, audit every query.

- Internal approvals API: MCP server — typed contract, OAuth-scoped permissions, consent/approval UX, discoverable by other hosts; schema cost is justified by governance and reuse.

- Token economics: each MCP tool schema is paid every turn; dozens of tools crowd context and degrade selection — progressive discovery/tool search, or CLI where knowledge is already in the weights.

- Security surfaces differ: CLI risks shell injection and ambient authority; MCP risks over-broad scopes, server trust/supply chain, and prompt-injected tool results — sandbox both, least privilege both.

- Governance: MCP gives central versioning, registry, revocation; CLI gives whatever version is on the box — pin and attest either way.

- Revisit metrics: schema tokens per task, tool-selection error rate, blocked/unsafe call rate, audit completeness, cost per completed task by surface.

## Diagram

```text
git -> CLI sandbox | database -> scoped MCP/CLI by audience
  internal API -> MCP (discovery, consent, audit) ; count schema tokens
```

## Worked example

Hypothetical worked example: 40 MCP tools averaging 300 schema tokens = 12k tokens per turn before the task starts; moving git+filesystem to sandboxed CLI and keeping 8 governed MCP tools cuts fixed context ~75% and tool-selection errors fall with the smaller surface.

## Alternates

- **All-MCP standardisation.** Wins in multi-host enterprise platforms where governance/discovery dominate token cost.

- **All-CLI with strong sandbox.** Wins for internal developer agents where speed and model familiarity dominate and blast radius is contained.

## Traps

- Free-form SQL or bash with ambient production credentials

- Ignoring schema-token cost until context is crowded out

- Assuming MCP equals secure regardless of scopes/server trust

- Exposing every API endpoint as a tool instead of designing the surface

- No audit trail on either surface

## Follow-ups

**1. When does a function tool beat both?**

Single host, single team, no discovery need: typed tool in-process, least moving parts.

**2. CLI sandbox escapes: your controls?**

No ambient credentials, network/filesystem allowlists, seccomp/container isolation, command audit, approval for destructive verbs.

**3. MCP server is compromised/upgraded maliciously. Mitigations?**

Pinned versions, signed/attested servers, scope minimisation, result sanitisation, kill-switch revocation.

**4. Tool count grows to 200. Design response?**

Progressive discovery, namespaced tool search, per-task tool subsets, retire unused tools on usage data.

**5. Writes via CLI: ever acceptable?**

Idempotent, allowlisted, approval-gated, audited — otherwise typed MCP/function tool with server-side checks.

**6. How do you test tool-selection quality?**

Eval set of intents -> expected tool/args; measure selection accuracy as surface grows.

## Rubric (/100)

| Criterion | Points |
|---|---:|

| Framing & correctness | 25 |

| Depth: primitives/trade-offs | 30 |

| Production/scale & failure modes | 25 |

| Metrics/evals & judgement | 20 |

## Closing

I choose per capability, not by fashion. Git goes to a sandboxed CLI because the model already knows it and schema tokens buy nothing there — but with allowlists, scoped credentials and a full audit log. Database reads and the approvals API become governed MCP or typed tools, because typed contracts, server-side scoping and revocation matter more than token cost when blast radius is real. Then I measure schema tokens per task, tool-selection errors and blocked calls, and revisit — the right surface is the one whose cost and risk I can prove, not assert.

## Sources

- Practice-style question built from Hossein Hashemi seed post 2026-12-28 and Addy Osmani's Agent Engineer course (personal open-source, Google ADK stack; author now at Anthropic — not an Anthropic course; FDE/business-value is poster framing), verified in sweep dossier. No company attribution. — https://lnkd.in/p/dBBcBPmF

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
