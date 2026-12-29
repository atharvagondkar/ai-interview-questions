---
title: 'Design an incident-investigation agent for a microservices platform whose current RCA accuracy is about 38%. What do you change first, and how do you prove it worked?'
group: System Design
order: 258
---
# Design an incident-investigation agent for a microservices platform whose current RCA accuracy is about 38%. What do you change first, and how do you prove it worked?

> Category: Incident / RCA agents · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

Your platform's incident agent proposes a root cause in the alert thread, but postmortem-confirmed accuracy is about 38%, so on-call engineers redo every investigation and MTTR has not moved. What do you change first, in what sequence, and how do you prove each change worked before shipping it?

## Angle

Treat 38% as a rigour problem, not a model problem: Khoj.AI reportedly went from about 38% to above 80% via change-first checks, typed tools, catalogue map, three viewpoints, memory and shadow replay. Accuracy and trust first, autonomy last, each step proven on replay.

## Model solution — key points

- Change-first investigation: deploy/config/flag/experiment/scaling timeline for the alerting service and its catalogue dependencies before symptom drill-down, with an explicit non-change branch (saturation, dependency outage) so the prior does not become a conclusion.
- Agent loop over typed, bounded tools: one tool per investigative question (recent changes, error delta, saturation, dependency health, memory search), window/cardinality/output caps in code, typed errors distinguishing empty, expired and backend-down, step and token budgets, checkpointed state for long incidents.
- Dependency map from the service catalogue, refreshed on a stated cadence, not rebuilt from sampled traces; owners and tiers included; blast-radius traversal bounded; staleness labelled in verdicts; cached read path for partial outages.
- Viewpoint-aware evidence: caller, proxy and callee views reconciled per hop, pod/node breakdowns, impact at absolute scale. Disagreement patterns encoded as deterministic checks, so the agent stops blaming callees for proxy/network faults.
- Incident memory with poisoning defences: feedback-weighted ranking (vote above similarity above recency), downvoted entries flagged and re-verified, batched evidence-backed writes, recurrence decay. Alert-storm collapsing so one incident gets one investigation.
- Proof before shipping: shadow replay of past incidents with the clock pinned to incident time, downvote/outcome/postmortem truth triangulated, expired data inconclusive, diagnosis and remediation graded separately, coverage reported beside accuracy. Remediation stays propose/approve-first until per-action evidence earns autonomy.

## Diagram

```text
Alert storm collapsed to one incident
        |
        v
Change timeline first, then symptoms
        |
        v
Typed tools + catalogue graph + viewpoints
        |
        v
Memory: similar incidents, vote-weighted
        |
        v
Verdict with evidence, or abstention
        |
        v
Shadow replay gates every candidate change
```

## Worked example

Hypothetical worked example (illustrative numbers only). Baseline replay, 180 incidents: 38% accuracy, 85% redo rate. Change-first plus typed tools: 61%, decoys included. Catalogue graph plus viewpoint reconciliation: 74%, killing the caller-blames-callee class. Vote-weighted memory: 79% on familiar incidents, nothing on novel ones, reported separately. Live: start-from-hypothesis past 65%, time-to-root-cause falls, then one reversible action class earns act-and-report. Each step had a pre-registered replay threshold.

The quantitative spine to state out loud is:

$$\text{value}\approx P(\text{correct})\times\text{minutes saved}-P(\text{confidently wrong})\times\text{minutes wasted}-\text{cost per investigation}$$

At 38% the second term eats the first, which is why engineers redo the work. The design goal is not raw accuracy but crossing the trust flip where verification replaces re-investigation — measured by redo rate, not just replay score.

## Deployment — AWS / GCP / Azure

AWS: CloudWatch alarms via EventBridge into a collapsing processor, ECS/EKS investigation service, DynamoDB/Postgres checkpointed state, cached catalogue graph, CloudWatch/X-Ray typed tools, approval actions via SSM with IAM-scoped roles. GCP: Cloud Monitoring via Pub/Sub, Cloud Run/GKE workers, Cloud SQL state, Cloud Trace/Logging tools, approval-gated Workflows with least-privilege service accounts. Azure: Azure Monitor via Event Grid, Container Apps/AKS workers, Cosmos DB/Postgres state, Application Insights tools, Automation runbooks with managed identities. All three: read-only tool credentials, separate failure domain where feasible, kill switch independent of alerting, replay that pins telemetry to incident time.

## Alternates

- Bigger/better model first: the reported Khoj lesson is the opposite — playbook, tools, data and evaluation moved accuracy; model swaps are evaluated on replay like everything else.
- Buy a vendor AI SRE: legitimate if it wins on your replay set; you still own catalogue, change data, memory portability and the eval denominator.
- Multi-agent specialists per domain: pays when domains genuinely split (telecom Core/RAN/IMS style); for one platform, a single loop with typed tools is simpler to evaluate and debug.

## Traps

- Quoting accuracy without denominator, or comparing live, lab and benchmark numbers as one scale.
- Symptom-first investigation that blames the alerting service; alert-only baselines do this almost always.
- Dependency graph rebuilt from sampled traces, missing quiet and fallback paths.
- Autonomy granted at launch instead of earned per action class; one bad remediation destroys the trust accuracy built.
- Evaluation with lookahead leakage or expired data scored as wrong, producing numbers nobody should ship on.

## Follow-ups

**1. What do you change first with one engineer-month?**
Change-first ordering and typed tools over existing telemetry, gated by shadow replay — highest accuracy per effort, no new platform dependencies.

**2. How do you prove it worked?**
Pre-registered replay thresholds per change, then live trust metrics: redo rate, start-from-hypothesis rate, false-hypothesis rate, time-to-root-cause, cost per correct diagnosis.

**3. The cause is not a change. Then what?**
Explicit non-change branch: saturation, dependency health, external causes; decoy deployments in replay keep change-first honest.

**4. How does memory avoid poisoning itself?**
Vote-weighted ranking, downvote flagging and re-verification, batched evidence-backed writes, observed-change requirement for credited fixes, recurrence decay.

**5. When may it remediate alone?**
Per action class: reversible, blast-radius-bounded, repeatedly approved, zero recurrences, rehearsed rollback, audit — demotion automatic on failure.

**6. What happens during an alert storm or telemetry outage?**
Collapsing to one investigation with bounded concurrency; degraded mode from cached change timeline/catalogue with evidence gaps stated and abstention where data is decisive.

## Closing

I would not start with a smarter model. I would encode the senior engineer's playbook — changes first, typed bounded tools, catalogue map, three viewpoints, vote-weighted memory — prove each step in shadow replay with honest denominators, and let autonomy be earned per action class after trust has flipped.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source (primary): Meesho engineering blog, Khoj.AI to 80% accuracy — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Source: Khushal Kumar, seed explainer post — https://lnkd.in/p/dtut_Run
- Source: Shubham Sharma (builder), Khoj.AI V2 — https://www.linkedin.com/posts/shubham-sharma-b1054373_from-hypothesis-to-answer-how-we-took-khojai-activity-7500076897469493248-pXbb
