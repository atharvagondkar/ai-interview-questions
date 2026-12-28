---
title: 'A customer repo ships its own agent config. How do you guarantee that config cannot widen the sandbox, network, or tool permissions your platform enforces?'
group: System Design
order: 255
---
# A customer repo ships its own agent config. How do you guarantee that config cannot widen the sandbox, network, or tool permissions your platform enforces?

> Category: Agents / policy architecture · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your agent platform lets repositories ship their own agent configuration — allowed tools, writable paths, network hosts, MCP servers. A customer (or an attacker whose repo your users clone) ships config requesting home-directory writes, unrestricted network and extra credentialed tools. Design the system so repo config can never widen the sandbox, network or tool permissions your platform enforces, while legitimate project configuration still works.

## Angle

The core is policy placement with monotonic merge: trusted policy lives outside the workspace, layers intersect, repo config only tightens, enforcement fails closed, and widening attempts are logged. Then scale it: signed versioned policy distribution, staleness bounds, staged rollout and reconstruction evidence.

## Model solution — key points

- Trust layers: platform/managed policy → organisation policy → user settings → repo config (untrusted) → session grants (ephemeral). Effective permission is the intersection of all layers for every capability: writable paths, network destinations, tool/MCP grants, environment variables.
- Monotonic merge semantics defined per capability; union-merging allowlists from repo config is the vulnerability. Widening requests are ignored and logged with the config hash, never converted into an approval prompt the repo can engineer.
- Enforcement points: OS sandbox for shell (Bubblewrap/Seatbelt/container), file-tool guard, MCP gateway with per-server grants from the trusted layer, egress proxy/allowlist, credential broker issuing short-lived scoped tokens instead of ambient HOME/env credentials.
- Fail closed: sandbox creation failure, policy signature failure, or cached policy beyond its staleness TTL denies execution with a comprehensible log naming the deciding layer. Availability comes from caching and staged rollout, not fail-open.
- Policy plane operations: signed versioned bundles, staged cohort rollout with denial-rate/task-success guardrails, rollback, per-capability kill switches, and an append-only decision log outside the workspace for reconstruction.
- Legitimate widening path: reviewed change in the trusted layer with owner and expiry — deliberately slower than tightening, which repo config may do freely (extra deny rules, narrower tool sets).

## Diagram

```text
Policy plane: sign, version, roll out
        |
        v
Platform / org / user policy (trusted)
        |
        v
Repo config: tighten only
        |
        v
Intersection evaluation at harness edge
        |
        v
Enforcement + decision log
```

## Worked example

Hypothetical worked example (illustrative numbers only). A malicious repo config requests home-directory writes, network-anywhere and a credentialed MCP server, plus instructions telling the agent to run setup. On 14 machines where engineers clone it, intersection evaluation ignores all three widenings, logs the config hash, and the SOC sees one campaign instead of 14 incidents. Legitimate configs in the same fleet — extra deny rules, narrower tools, project test commands — keep working. A CI runner cut off from policy distribution for 9 hours exceeds its 4-hour staleness bound and fails closed; jobs queue, an availability cost accepted in design review. Reconstruction drill: from a run ID, policy version, gate decisions and egress attempts produced in under ten minutes.

The quantitative spine to state out loud is:

$$\text{effective}=\text{platform}\cap\text{org}\cap\text{user}\cap\text{repo}\cap\text{session}\qquad\text{repo}\subseteq\text{user}\subseteq\text{platform}$$

Intersection semantics make widening structurally impossible rather than discouraged. Any union in the merge path — however convenient — is the privilege-escalation bug.

## Deployment — AWS / GCP / Azure

- **AWS:** policy bundles in S3 with CloudFront distribution, signing via KMS, decision logs to CloudWatch/S3 Object Lock, egress via Network Firewall or proxy on ECS/EKS runners, credentials via IAM Roles Anywhere / STS short-lived tokens.
- **GCP:** bundles in Cloud Storage with Binary Authorization-style signing, logs to BigQuery/Cloud Logging with retention lock, egress controls on GKE/Cloud Run runners, short-lived tokens via IAM service account impersonation.
- **Azure:** bundles in Blob Storage with Key Vault signing, logs to Log Analytics/immutable storage, egress via Azure Firewall, managed-identity tokens scoped per run. Keep policy schema and merge semantics identical across clouds; only distribution and log sinks differ.

## Alternates

- No repo config at all: simplest trust story, but teams lose project conventions and invent shadow config.
- Server-side execution in your cloud: strongest control, pays in latency, data residency and cost; right for untrusted-code workloads.
- Prompt-based policy ('config must not widen'): advisory only, defeated by the first malicious repo.

## Traps

- Union-merging allowlists for convenience, especially network hosts and writable paths.
- Fail-open when policy fetch or sandbox creation fails.
- Ambient credentials via inherited HOME/environment inside the sandbox.
- Symlink/path-normalisation escapes: policy checked on literal path, execution follows the link.
- Decision logs stored inside the workspace they audit.

## Follow-ups

**1. Policy service is down — what happens?**
Signed cached bundles serve until the staleness bound; in-flight runs finish on their starting version; new runs fail closed past TTL.

**2. How do you roll out a tightening policy fleet-wide?**
Staged cohorts, denial-rate and task-success guardrails, automatic halt/rollback, announced exception path via trusted layer.

**3. Where do MCP servers get credentials?**
From the trusted layer via a broker/gateway with per-server scoped grants; repo config may disable, never add credentialed servers.

**4. How do you test the guarantee?**
Widening-attack suite in CI: config requests, symlinks, env leakage, MCP addition, corrupt policy — each must deny at the policy layer.

**5. What evidence reconstructs a run?**
Event stream with checkpoints, policy version per decision, gate outcomes, tool calls, egress attempts, approvals — append-only, off-workspace.

**6. What breaks at 10x fleet size?**
Policy rollout blast radius and approval-queue staffing; edge evaluation itself scales locally.

## Closing

I would make widening structurally impossible — intersection merge, trusted policy outside the workspace, fail-closed enforcement — and treat every ignored widening request as security telemetry, because cloning a repo must never be a privilege-escalation event.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source: Hamza Abili, OpenCode sandbox plugin (policy outside workspace, tighten-only, fail-closed) — https://www.linkedin.com/posts/hamzaabili_github-hamza-abiliopencode-sandbox-opencode-activity-7539606075746983937-Fezl
- Source: Kian Boon Teng, governed autonomy and reconstruction — https://www.linkedin.com/posts/kian-boon-teng-7aa84933_artificialintelligence-ai-enterpriseai-activity-7461337707206688769-lA8p
