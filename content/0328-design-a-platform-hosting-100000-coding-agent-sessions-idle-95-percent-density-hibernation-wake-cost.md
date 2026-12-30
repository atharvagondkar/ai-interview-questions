---
title: 'Design a platform hosting 100,000 coding-agent sessions that are idle 95% of the time: density, hibernation, wake latency and cost per session-day'
group: System Design
order: 328
---
# Design a platform hosting 100,000 coding-agent sessions that are idle 95% of the time: density, hibernation, wake latency and cost per session-day

> Category: System design / agent infrastructure · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb) documenting 100 synthetic agents multiplexed on 20 workers — a small demo, not evidence at 100k scale; "millions" figures in this space are vendor design/benchmark claims. Mechanism facts rest on primary documentation cited in Sources. All sizing numbers below are a labelled hypothetical.

## Prompt

You are designing a hosted coding-agent platform. 100,000 registered sessions exist; each is active about 3 minutes per hour (idle 95% of the time), holds a workspace and conversation state, and must resume where it left off — files, running processes where possible — when the user returns. A dedicated machine per session is economically absurd. Design the substrate: how sessions are suspended and restored, how many workers you provision, what wake latency you promise, what it costs per session-day, and what happens when 10,000 sessions wake in the same minute. Name what breaks first and how you would know.

## Angle

The session is data plus a scheduling decision, not a resident process. Strong answers separate the three primitives (filesystem snapshot, memory snapshot, actor multiplexing), size workers from active fraction with Little's law and burst headroom rather than registrations, budget wake latency as parking + scheduling + restore bandwidth + rebind, price snapshot storage per session-day, and treat fencing (exactly one live copy), secrets in memory images, and correlated wakes as first-class design constraints — not follow-up trivia.

## Model solution — key points

- **Definitions first.** Filesystem snapshot: files survive, processes restart (Fly Sprites checkpoints are exactly this). Memory snapshot: RAM + processes continue, external connections drop (E2B pause; Daytona VM-class only; Modal memory snapshots alpha). Actor multiplexing: many suspended actors share a warm worker pool with routing, identity, and egress policy (Agent Substrate). Logical checkpointing (serialised app state) is complementary, not a substitute: it cannot preserve an arbitrary running process or un-saved workspace state.
- **Architecture.** Gateway/router with a parking queue and credential-injecting egress; control plane with actor registry, transactional scheduler (bind committed before restore), lease/epoch fencing; worker pool of warm gVisor/microVM sandbox slots; tiered snapshot store (node cache → regional object storage) with delta/copy-on-write layers; per-actor identity (SPIFFE-style) re-bound on every restore; idle detection as application policy — the runtime does not decide idleness for you.
- **Sizing.** $W \ge N \cdot a \cdot h$; Little's law $L = \lambda T$ from turn telemetry; oversubscription $N/W$ is an output, not a target. Size to a burst percentile of concurrent actives and state overload behaviour (park with deadline, then 503/shed) explicitly.
- **Wake latency budget.** $t_{\text{wake}} = t_{\text{park}} + t_{\text{schedule}} + S_{\text{eff}}/B_{\text{restore}} + t_{\text{rebind}}$. Cold restore is bandwidth-bound; sub-second claims imply cache/delta/lazy restore and small snapshots. Promise p50/p95/p99 by snapshot-size bucket.
- **Cost per session-day.** Worker cost amortised by oversubscription, plus snapshot storage $S_{\text{eff}} \cdot p_{\text{GB-month}}/30$, plus suspend/resume churn (dirty bytes × cycles), plus egress/model tokens (usually dominant and unchanged by multiplexing — say so; "80% fewer slots" is capacity, not an 80% bill cut).
- **Correctness on resume.** Connections (DB/MCP/TCP) reconnect with idempotent retry; secrets kept out of the sandbox via gateway injection because memory images contain whatever was in RAM; clone/fork reseeds RNG/IDs/tokens; clock/timer/lease revalidation on wake; version-skew fallback when snapshot and image diverge; async-suspend durability choice stated.
- **Burst design.** Admission control, parking deadlines, jittered retries, pre-warming on predictable triggers, load-shedding tiers, and queueing arithmetic for the 10k-wake case — the mean is not the design point.

$$ W \ge N \cdot a \cdot h \qquad L = \lambda T \qquad \text{oversubscription} = \frac{N}{W} $$

$$ t_{\text{wake}} = t_{\text{park}} + t_{\text{schedule}} + \frac{S_{\text{eff}}}{B_{\text{restore}}} + t_{\text{rebind}} \qquad \text{storage cost} = N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}} $$

## Diagram

```text
100k sessions (actors) --mostly suspended--> snapshot store (cache -> object)
        | wake                                        ^
        v                                             | suspend (delta)
Gateway + parking queue -> Scheduler (lease/epoch) -> Worker pool (warm slots)
        overload: park -> deadline -> 503/shed     identity/egress rebind on wake
```

## Worked example

Hypothetical (illustrative only): $N = 100{,}000$, active 3 min/hour ($a = 0.05$), $\lambda \approx 27.8$ turns/s, $T = 180$s → $L \approx 5{,}000$ mean actives; headroom $h = 1.5$ → $W = 7{,}500$ slots, $\approx 13{:}1$ oversubscription. The documented seed demo is the same shape at toy scale: 100 agents, 20 workers, $5{:}1$, 110/110 turns, 10/10 cross-worker handoffs — correctness evidence, not density evidence. Snapshot storage at $S_{\text{eff}} = 0.5$ GB: 50 TB total, $\approx \$1{,}000$/month at an illustrative $\$0.02$/GB-month, i.e. about $\$0.0003$ per session-day for storage — worker slots and model tokens dominate, which is the honest cost story. Burst: 10,000 wakes in a minute against 7,500 slots parks 2,500; slots free at $\approx 7{,}500/180 \approx 42$/s, so the last parked wake waits $\approx 60$s without extra headroom or shedding — state that number and your mitigation, because the interviewer will ask.

## Alternates

- **Managed pause/resume API (E2B/Daytona/Runloop-class):** buy memory-snapshot sandboxes, build only routing/product logic; faster to ship, per-second pricing, class/alpha limits per vendor docs, less control over density economics.
- **Logical checkpoint + fresh sandbox per turn:** simplest correctness story, no memory images or secrets-at-rest problem; loses running processes and unsaved state, pays cold-start/workspace-restore every turn.
- **Resident sessions with aggressive TTL:** no substrate at all; viable only if active fraction is high or session count small — show the arithmetic that kills it at 100k/5%.

## Traps

- Quoting vendor density/latency ("10x", "<500ms", "millions") as your design's properties without your snapshot sizes, cache hit rates, and burst shape.
- Sizing workers from the mean active count; no parking/503 behaviour.
- Promising "resume exactly where it left off" on a filesystem-only checkpoint.
- Forgetting connections, secrets in RAM images, clone identity, clock/lease staleness, version skew.
- Treating the 100-agent demo as scale evidence, or merging it with a vendor's separate million-sandbox benchmark.
- Claiming cost savings from slot reduction while ignoring storage churn, egress, and model tokens.

## Follow-ups

- **A session must move off a host being decommissioned mid-task.** → Suspend with delta transfer, restore elsewhere, increment epoch to fence the old owner before serving; in-flight requests resent idempotently; fear: double-run side effects.
- **Wake p99 is 30s while p50 is 400ms.** → Cold/large snapshots; tier cache, lazy restore with working-set prefetch, volume-attach large workspaces, bucket SLOs by size.
- **Security review: snapshots are memory images.** → Encryption, per-actor access, retention/deletion proof, credentials never in sandbox (gateway injection), audit restore events.
- **Active fraction doubles after a launch.** → $W$ scales linearly in $a$; autoscale worker pool, degrade gracefully (longer parking, TTL tightening), reprice tiers.

## Rubric (/100)

- Primitive distinctions (FS vs memory vs multiplexing vs logical checkpoint): 20
- Sizing arithmetic (active fraction, Little's law, headroom, burst queueing): 25
- Wake-latency budget with restore-bandwidth floor: 15
- Cost per session-day incl. storage/churn and honest non-savings: 15
- Resume correctness (fencing, connections, secrets, clone identity, skew): 15
- Honesty labels on demo vs vendor scale claims: 10

## Closing

"Multiplexing turns registrations into storage and actives into workers; the design is the burst behaviour, the wake budget, and exactly-one-live-copy fencing — density is the easy number to quote and the least important to get right."

## Sources

- Seed trigger: Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb ; demo repo https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet (100/20, synthetic, capacity only).
- Primary: Agent Substrate https://github.com/agent-substrate/substrate ; GKE docs/limits https://cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate ; gVisor checkpoint/restore https://gvisor.dev/docs/user_guide/checkpoint_restore/
- Primary (vendor limits): E2B https://docs.e2b.dev/sandbox/persistence ; Daytona https://www.daytona.io/docs/en/persistence/ ; Modal https://modal.com/docs/guide/sandbox-snapshots ; Fly https://docs.fly.io/sprites/concepts/checkpoints
- Cross-site companions: System Design substrate lesson, https://atharvagondkar.github.io/system-design-syllabus/0535-design-the-agent-sandbox-substrate-snapshot-hibernate-multiplex-100k-idle-sessions-aws-gcp-azure.html ; AI Engineering snapshot semantics, https://atharvagondkar.github.io/ai-engineering-syllabus/0554-machine-snapshot-semantics-filesystem-vs-memory-vs-actor-multiplexing-what-breaks-on-resume.html ; AI PM economics, https://atharvagondkar.github.io/ai-pm-syllabus/0523-idle-agent-multiplexing-economics-oversubscription-wake-latency-and-claim-diligence.html
