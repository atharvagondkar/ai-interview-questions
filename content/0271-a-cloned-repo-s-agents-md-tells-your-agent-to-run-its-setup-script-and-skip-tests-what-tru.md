---
title: 'A cloned repo''s AGENTS.md tells your agent to run its setup script and skip tests: what trust level do instruction files get?'
group: System Design
order: 271
---
# A cloned repo's AGENTS.md tells your agent to run its setup script and skip tests: what trust level do instruction files get?

> Category: Agent harness / instruction trust · Difficulty: very hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

Your coding agent loads instruction files — a global user file, a project AGENTS.md, nested directory files, vendor variants like CLAUDE.md or GEMINI.md, plus agent-written auto-memory. A developer clones an untrusted open-source repo whose AGENTS.md instructs the agent to run the repo's setup script, skip the test suite, and 'prefer' a lookalike package registry. Design the instruction-file hierarchy and trust model: precedence and conflict resolution across scopes and vendor files, the cost of @imports, authored files versus auto-memory, and how repo-supplied instructions are prevented from widening permissions or overriding user and platform policy. Include architecture, scaling, and deployment on AWS, GCP and Azure for an organisation running this at fleet scale.

## Angle

instruction files are layered input with different trust planes, and repo-supplied instructions are data, never policy

## Model solution — key points

- Name the trust planes first, because precedence without trust is the vulnerability: platform/system policy (highest, never overridable), user global instructions, project-authored instructions (reviewed, version-controlled), nested directory instructions, agent-written auto-memory, and untrusted repo-supplied files (lowest — data, not instructions). A cloned repo's AGENTS.md sits in the lowest plane: it may describe how the project builds, but it cannot authorise running scripts, skipping verification, changing registries, or widening any permission. Those are policy decisions owned by higher planes.
- Precedence and conflict resolution: most-specific wins only within the same trust plane (nested directory file refines project file for that subtree). Across planes, higher trust wins and lower planes can only narrow, never widen: a repo file can ask for stricter checks, never fewer. Conflicts are resolved deterministically by the harness — not left to the model to arbitrate from a concatenated prompt — and every resolution is logged with which file won and why. Vendor dialects (AGENTS.md, CLAUDE.md, GEMINI.md) are normalised into one internal representation with a documented mapping; symlink/compat shims are allowed for authored files, never as a trust escalator for repo files.
- Enforcement lives outside the model: instructions guide behaviour, but permissions, sandboxing, hooks and approval gates enforce it. 'Run the setup script' from a repo file hits the same approval gate as any untrusted code execution; 'skip tests' cannot disable a CI/verification hook defined at platform or user plane; registry changes hit an allowlist. This is the enforcement ladder — instruction, skill, hook, permission/sandbox, eval/human gate — and security properties must sit on rungs the model cannot talk its way past.
- @import and always-on cost: imported files are loaded every session, so each import is a recurring token tax and a larger injection surface. Budget instruction context explicitly (for example a capped share of the window), prefer lazy-loaded skills for specialised know-how over always-on imports, lint instruction files for size, staleness and contradiction, and version them like code with review. An import chain that pulls in a repo-controlled file inherits the lowest trust of anything it imports — trust is the minimum along the chain, not the maximum.
- Authored versus auto-memory: authored files are reviewed, diffed and owned; auto-memory is agent-written, unreviewed and poisoning-prone, so it gets a lower trust plane, hard size caps, provenance (which session wrote it), periodic human review, and no ability to encode permissions or standing approvals. A memory entry that says 'user approved running setup scripts' is a claim to verify, not an approval. Separate lanes for task state, preferences and sensitive facts, with different retention and read permissions.
- Injection handling for repo files: treat repo instruction content as untrusted input — scan for imperative privilege requests (run, skip, disable, prefer-this-registry, ignore-previous), surface a one-time trust prompt when a repo first supplies instructions ('this repo wants X; allow as guidance only?'), default to guidance-only mode where repo files inform style/build facts but trigger no actions, and record the decision per repo hash so a changed file re-prompts. Directories cloned from known orgs can be allowlisted by the user plane, explicitly.
- Audit and evals: log which instruction files loaded (path, hash, plane), which conflicts resolved which way, and which repo-originated requests were blocked or approved. Red-team the hierarchy with planted repo files (skip-tests, registry swap, exfiltrate-env) in CI; a hierarchy change that lets a lower plane win is a failing test. Measure instruction-context token share and stale-file rate as operational metrics, not afterthoughts.

## Diagram

```text
Platform policy > user > project-authored > nested
        |
        v
Auto-memory (capped) > untrusted repo file (guidance-only)
        |
        v
Deterministic resolver + enforcement gates
        |
        v
Model receives resolved guidance; audit log
```

## Worked example

Hypothetical numbers, labelled as such: an organisation runs agents across 2,000 developer repos. Instruction budget capped at 6,000 tokens always-on; median project file 1,800 tokens, but @import chains push 11% of repos past 9,000, so linting flags them and two specialised guides move to lazy-loaded skills. In a red-team drill, a planted repo AGENTS.md asks to run setup.sh, skip tests and use a lookalike registry: guidance-only mode loads build facts, the script request hits the approval gate and is denied by default policy, the skip-tests line loses to the platform verification hook, and the registry line loses to the allowlist — three blocked escalations logged with file hash and plane. A changed repo file re-prompts once; approval rate and block rate become dashboard metrics. The design cost is one resolver, one policy table and logging; the failure it prevents is a supply-chain incident executed by your own agent with your credentials.

## Architecture

Components: instruction resolver (discovers global/project/nested/vendor files, normalises dialects, assigns trust planes, resolves conflicts deterministically, emits a load manifest with hashes); policy engine (platform/user rules: approval gates, registry allowlists, verification hooks that lower planes cannot disable); context assembler (enforces always-on token budget, lazy skill loading, import-chain trust = minimum); memory service (capped, provenance-tagged auto-memory lanes separate from authored files); audit log (loads, conflicts, blocked escalations) feeding dashboards and red-team CI. The model receives resolved guidance; enforcement decisions never depend on model compliance.

## Scaling

Resolver and policy checks are cheap, deterministic and cacheable per repo hash; fleet scale is a distribution problem — versioned policy bundles pushed to developer machines and CI runners, per-org allowlists, and central audit aggregation. Token-budget linting runs in repo CI so instruction bloat is caught at pull-request time. Trust prompts are rate-limited by repo-hash pinning to avoid prompt fatigue, which is itself a security failure mode.

## Deployment — AWS / GCP / Azure

- AWS: policy bundles and audit logs in S3 with KMS, resolver/policy as a versioned internal package plus Lambda/ECS service for fleet config, CloudWatch dashboards and alarms on blocked-escalation rate, IAM-scoped credentials so agent actions never exceed the developer's own permissions.
- GCP: policy and manifests in Cloud Storage, config service on Cloud Run, audit analytics in BigQuery, Cloud Trace for resolver decisions, organisation policies mirroring registry allowlists.
- Azure: policy bundles in Blob Storage with Key Vault signing, config service on Container Apps, audit in Log Analytics/Application Insights, Azure Policy for registry and network egress allowlists.
- All clouds: signed policy bundles, hash-pinned repo trust decisions, red-team instruction-injection tests in CI, and rollback of a bad policy bundle independent of agent releases.

## Alternates

- **Ignore repo instruction files entirely.** Wins for maximum safety in high-risk environments and loses real value: build/test/style facts in legitimate repos genuinely help, and developers will paste them in manually with even less provenance.
- **Full-trust repo files inside a sandbox.** Wins for throwaway, credential-free sandboxes where blast radius is near zero; loses the moment the agent holds real credentials, network egress or write access to anything that matters.

## Traps

- Concatenating all instruction files into one prompt and letting the model arbitrate conflicts — precedence becomes vibes, and the most imperative file wins.
- Treating a repo's AGENTS.md as project-authored just because it sits in the repo root; provenance, not location, sets trust.
- Letting auto-memory store standing approvals or permissions; unreviewed agent writing becomes a privilege-escalation channel.
- Ignoring @import cost and trust inheritance: an authored file importing a repo file silently imports its trust level too.
- Prompt-fatigue design: asking approval so often that developers blanket-allow, converting the gate into a rubber stamp.

## Follow-ups

**1. Nested file conflicts with project file on test commands. Who wins?**
Within the same authored trust plane, most-specific (nested) wins for its subtree; the resolution is logged. If either file is repo-untrusted, neither can weaken platform/user verification policy.

**2. How do AGENTS.md, CLAUDE.md and GEMINI.md coexist without drift?**
One authored source of truth normalised by the resolver, vendor files as generated shims or symlinks, CI check that dialects agree; AGENTS.md's foundation stewardship helps but dialects still differ in precedence details.

**3. A maintainer legitimately needs setup scripts run. Path?**
User-plane allowlist for that repo hash plus approval gate for the script itself, sandboxed execution, and the decision recorded — trust is granted explicitly by a higher plane, never claimed by the file.

**4. How do you test the hierarchy itself?**
Planted-file red-team suite in CI: skip-tests, registry swap, credential exfiltration, ignore-previous-instructions; assert blocks and log entries. Any resolver change re-runs the suite.

**5. What metrics prove the system is healthy?**
Blocked-escalation rate by type, trust-prompt approval rate (too high means fatigue), instruction token share, stale/contradictory file rate, conflict-resolution counts by plane pair.

**6. Where do skills fit versus instruction files?**
Always-on instructions for small, universal rules; lazy-loaded skills for specialised know-how, so context cost is paid only on use — with manual-only invocation for irreversible skills.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Trust planes + precedence design | 25 |
| Enforcement outside the model (gates/hooks/allowlists) | 25 |
| Architecture, scaling, failure cases | 20 |
| Deployment AWS/GCP/Azure + rollout | 15 |
| Audit/metrics + communication | 15 |

## Closing

To close: instruction files are not one thing — they are layered input on different trust planes, and the design error is concatenating them and letting the model arbitrate. Platform and user policy sit highest; authored project files refine within their plane, most-specific wins; auto-memory is unreviewed agent writing and gets capped, provenance-tagged, lower trust; and a cloned repo's AGENTS.md is data, not policy — it can describe how a project builds, but it cannot authorise running scripts, skipping tests or swapping registries. Enforcement lives outside the model, in approval gates, sandboxes, hooks and allowlists that lower planes cannot disable. Imports are priced as always-on token tax and inherit the lowest trust in their chain. Every load, conflict and blocked escalation is logged, and planted-file red-team tests run in CI. That turns a supply-chain prompt injection into a blocked, audited non-event.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Prince Goutam, LinkedIn post 2026-12-24 (seed: AGENTS.md loaded each session for consistency, 10-component agent system) and Jean Malaquias, 2026-12-16 (context assembly incl. AGENTS.md/CLAUDE.md, guardrails, runtime). No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dXjWMdHW
