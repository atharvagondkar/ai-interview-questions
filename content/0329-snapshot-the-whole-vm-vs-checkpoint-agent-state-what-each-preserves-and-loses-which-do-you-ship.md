---
title: 'Snapshot the whole VM vs checkpoint agent state: what each preserves and loses, and which do you ship?'
group: AI Engineering
order: 329
---
# Snapshot the whole VM vs checkpoint agent state: what each preserves and loses, and which do you ship?

> Category: Agents / runtime design · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb) whose demo multiplexes 100 synthetic agents on 20 workers via machine snapshots; the demo does not test Codex/Claude Code and its "100% open source" framing does not survive layer inspection (proprietary model + cloud in the recorded run). Semantics below rest on primary documentation in Sources; sizing numbers are a labelled hypothetical.

## Prompt

Your agent already checkpoints its state every step — conversation, plan, tool results — and can resume from a checkpoint on a fresh machine. A customer (or your platform team) asks: why not snapshot the whole VM/sandbox instead, memory and all, and resume it on another host exactly where it left off? Compare the primitives honestly: what does each preserve, what does each lose, what new failure modes does the machine snapshot introduce, and which do you ship for (a) a coding agent with a large workspace and long idle gaps, and (b) a regulated workflow agent with strict audit requirements? Include the arithmetic that informs the choice.

## Angle

Checkpointing preserves *meaning*; snapshotting preserves *machine state*. The snapshot wins on fidelity (running processes, unsaved files, in-flight computation) and loses on everything that makes state inspectable, portable, and safe: secrets in RAM, clone identity, version skew, opaque restore, storage churn. The strong answer ships a hybrid with explicit boundaries — logical checkpoint as the source of truth, machine snapshot as an optimisation with a fallback — and can price both.

## Model solution — key points

- **Definitions.** Logical checkpoint: serialised application state (conversation, plan, tool outputs, pointers to artifacts), versioned by your schema, resumable anywhere your code runs. Filesystem snapshot: files only, fresh boot (Fly Sprites checkpoints). Memory snapshot: files + RAM + processes, connections drop (E2B pause; Daytona VM-class only; Modal alpha). Actor multiplexing: memory snapshots plus pooled scheduling/identity/egress (Agent Substrate). Do not let "snapshot" float unqualified in the answer.
- **What the VM snapshot preserves that checkpointing loses:** running processes and their in-memory state, unsaved buffers, installed-but-uncommitted workspace changes, background jobs (frozen), exact tool/runtime state. What it still loses: open network connections (DB/MCP/TCP must reconnect), wall-clock continuity, external system state that moved on while asleep, GPU state in most documented implementations.
- **What checkpointing preserves that snapshots lose:** inspectability and audit (state is data you can diff, redact, replay), portability across versions/models/providers, selective retention/deletion, cheap storage (kilobytes–megabytes vs gigabytes), deterministic recovery semantics. A memory image is opaque, version-locked to runtime/hardware compatibility, and contains every secret that was in RAM.
- **New failure modes from snapshots:** secrets at rest in snapshot storage; clone identity (RNG seeds, IDs, cached tokens duplicated on fork/restore — reseed post-start); double-run without lease/epoch fencing; async-suspend loss if the node dies before upload; restore tail from cold/large images; version skew silently running old code; snapshot-store blast radius.
- **Arithmetic.** Density: $W \ge N \cdot a \cdot h$, $L = \lambda T$ — snapshots are what make oversubscription possible for stateful sessions. Storage: $N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}}$ plus churn (dirty bytes × suspend cycles). Wake: $t_{\text{wake}} \ge S_{\text{eff}}/B_{\text{restore}} + t_{\text{schedule}} + t_{\text{rebind}}$ cold, versus checkpoint resume $\approx$ boot + state load + workspace fetch. Compare at your real workspace/snapshot sizes, not vendor demo sizes.
- **Decision.** (a) Coding agent, large workspace, long idle: hybrid — checkpoint as source of truth, memory/filesystem snapshot as fast-resume cache with TTL, volume-attach for the workspace, fallback to checkpoint resume on snapshot miss/skew; multiplex workers for density. (b) Regulated workflow: checkpoint-first, snapshots only if encrypted, retention-bound, auditable, and deletable — often filesystem-only or none, because audit/replay/redaction requirements dominate wake latency.
- **Claim diligence if the customer cites the seed:** 100/20 demo is documented, synthetic, capacity-only; "millions" is a vendor design/benchmark claim from a different workload; runtime compatibility with Codex/Claude Code is not demo coverage. Offer to load-test at their session count and workspace size instead of trading screenshots.

$$ W \ge N \cdot a \cdot h \qquad L = \lambda T \qquad \text{oversubscription} = \frac{N}{W} $$

$$ \text{snapshot storage} = N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}} \qquad t_{\text{wake}} \ge \frac{S_{\text{eff}}}{B_{\text{restore}}} + t_{\text{schedule}} + t_{\text{rebind}} $$

## Diagram

```text
Logical checkpoint:  [conversation][plan][tool results]  -> resume anywhere,
                     inspectable, versioned, small, loses processes/unsaved state
Filesystem snapshot: [workspace files]                    -> fresh boot, files kept
Memory snapshot:     [files][RAM][processes]              -> continue mid-run,
                     connections drop, secrets/clone/skew risks
Hybrid ship: checkpoint = truth; snapshot = TTL cache; fallback = checkpoint
```

## Worked example

Documented demo (not hypothetical): 100 agents on 20 workers ($5{:}1$), 110/110 turns, 10 returning agents resumed on different workers and passed row-level file + conversation checks — the snapshot preserved both layers the check exercised. Hypothetical comparison (illustrative only): 100,000 sessions, $a = 0.05$, $h = 1.5$ → $W = 7{,}500$ workers ($\approx 13{:}1$). Snapshot storage at $S_{\text{eff}} = 0.5$ GB is 50 TB ($\approx \$1{,}000$/month at an illustrative $\$0.02$/GB-month); checkpoint storage at a hypothetical 200 KB/session is 20 GB — three orders of magnitude apart, before churn. Wake: cold snapshot restore $\ge 0.5$s at 1 GB/s for 0.5 GB, $\ge 4$s for a 4 GB workspace image; checkpoint resume pays sandbox boot plus workspace fetch but is version-portable. The numbers argue hybrid: snapshot for latency/density, checkpoint for truth/portability, TTL so stale images die.

## Alternates

- **Snapshot-only:** best fidelity and density; accept opaque state, secrets-at-rest programme, version-lock, and no audit replay. Defensible for ephemeral dev environments.
- **Checkpoint-only:** best audit/portability; accept cold starts, lost processes, and re-deriving workspace state. Defensible for regulated/short-turn workloads.
- **Managed pause/resume API:** rent memory snapshots (E2B/Daytona-class) instead of building the substrate; inherit class/alpha limits from vendor docs.

## Traps

- Saying "resume exactly where it left off" without the connection/clock/external-state exceptions.
- Treating a filesystem checkpoint as process continuation.
- Ignoring secrets in RAM images, clone identity, fencing, async-suspend loss, version skew.
- Comparing vendor demo snapshot sizes/latencies to your production workspaces.
- Presenting the seed demo as proof at scale, or its open-source/Codex framing as verified.

## Follow-ups

- **Fork one session into five parallel attempts.** → Snapshot fork with post-start reseeding of IDs/RNG/tokens, per-fork identity/egress, checkpoint lineage recorded for audit.
- **Snapshot restore fails after a runtime upgrade.** → Compatibility check + rootfs/checkpoint fallback path; never strand the session.
- **Compliance asks to delete a user's data.** → Checkpoint rows, snapshot images, deltas, caches, backups — deletion must cover every layer, with proof.
- **Idle gaps are minutes, not hours.** → Recompute: resident or filesystem-only may beat memory-snapshot churn; arithmetic over fashion.

## Rubric (/100)

- Primitive definitions and preserve/lose table: 25
- Snapshot-specific failure modes (secrets, clone, fencing, skew, durability): 20
- Density/storage/wake arithmetic at stated sizes: 20
- Hybrid decision with boundaries for both scenarios: 20
- Honesty labels on seed/vendor claims: 15

## Closing

"Checkpoint the meaning, snapshot the machine only as a cache — and price the cache in gigabytes, seconds, and secrets before promising anyone it resumes exactly where it left off."

## Sources

- Seed trigger: Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb ; demo repo https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet (100/20, synthetic, capacity only; Codex/Claude Code untested in demo).
- Primary: Agent Substrate https://github.com/agent-substrate/substrate ; GKE limits (no auto-suspend, connections/external volumes excluded, parking 503, Tags) https://cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate ; gVisor checkpoint/restore https://gvisor.dev/docs/user_guide/checkpoint_restore/
- Primary (vendor limits): E2B https://docs.e2b.dev/sandbox/persistence ; Daytona https://www.daytona.io/docs/en/persistence/ ; Modal https://modal.com/docs/guide/sandbox-snapshots ; Fly https://docs.fly.io/sprites/concepts/checkpoints
- Cross-site companions: AI Engineering snapshot semantics, https://atharvagondkar.github.io/ai-engineering-syllabus/0554-machine-snapshot-semantics-filesystem-vs-memory-vs-actor-multiplexing-what-breaks-on-resume.html ; System Design substrate, https://atharvagondkar.github.io/system-design-syllabus/0535-design-the-agent-sandbox-substrate-snapshot-hibernate-multiplex-100k-idle-sessions-aws-gcp-azure.html ; AI PM economics, https://atharvagondkar.github.io/ai-pm-syllabus/0523-idle-agent-multiplexing-economics-oversubscription-wake-latency-and-claim-diligence.html
