---
title: 'Deploy an incident/RCA copilot into a regulated customer''s operations centre. Baseline, architecture, security and autonomy — what do you promise?'
group: Forward Deployed Engineering
order: 261
---
# Deploy an incident/RCA copilot into a regulated customer's operations centre. Baseline, architecture, security and autonomy — what do you promise?

> Category: Forward-deployed incident agents · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material.

## Prompt

A regulated operator wants an AI copilot in its operations centre to cut time-to-root-cause. Data cannot leave their environment, public model APIs are restricted, every action needs approval and audit. Design the deployment and success contract: what do you promise, and what do you refuse to promise?

## Angle

The strong FDE answer starts with the customer's actual bottleneck and a measured baseline before agent code, then designs for the constraints as features: domain-specialist routing, telemetry via governed tools, secrets never in prompts, least-privilege per tool, offline/private model layer, human approval with rollback, observability on the agent itself. The public anchor is a telecom NOC deployment reporting time-to-RCA from about 45 to about 9 minutes (author-reported) — useful as a shape, never as your promise.

## Model solution — key points

- Diagnose before building: measure time-to-RCA baseline by incident class, alert volume, correlation burden and where engineers actually lose time. The stated problem is often wrong — detection may be fine while cross-domain signal correlation is the bottleneck — and without a baseline there is no value story or success contract.
- Architecture for the environment: supervisor routing to domain-specialist agents (for telecom: core, voice, radio, platform) each with retrieval over specs/runbooks plus live telemetry through governed MCP-style tools on the customer's observability stack; alarm correlation collapsing duplicates into single incidents; bounded investigation with abstention and clarification when evidence is insufficient.
- Security as a feature: secrets in the customer's vault, never in prompts; least-privilege RBAC per tool; scanned/hardened images; deployment via their Helm/Kubernetes standards; full audit trail of evidence, hypotheses, approvals and actions; auto-rollback for any approved action.
- Offline/private model layer: customer-hosted or VPC-contained models where public APIs are barred, with the accuracy/cost trade-off stated honestly and evaluated on replayed customer incidents, not vendor benchmarks. Data residency and retention follow the customer's regulator, not your defaults.
- Autonomy boundaries in writing: read-only investigation first, every remediation human-approved and reversible, promotion per action class only on evidence the customer reviews. The copilot lives inside tools engineers already use; a separate dashboard nobody opens during an incident is a failed deployment.
- Success contract on measured outcomes: time-to-RCA by class, alarm correlation rate, diagnosis accuracy on customer-confirmed truth, approval/audit compliance — with pre-agreed thresholds and a walk-away if the baseline shows the bottleneck is elsewhere.

## Diagram

```text
Baseline: time-to-RCA by incident class
        |
        v
Alarm correlation: one incident, one investigation
        |
        v
Supervisor routes to domain specialists
        |
        v
Governed telemetry tools, vault-held secrets
        |
        v
Human approval, reversible actions, audit
        |
        v
Measured outcomes vs contract thresholds
```

## Worked example

Hypothetical worked example (illustrative numbers only). Baseline study finds median time-to-RCA of 44 minutes, but decomposition shows detection takes 2 minutes, cross-domain correlation 25, and waiting for the right specialist 17 — the bottleneck is correlation and routing, not alerting speed, which is what the customer initially asked to fix. The deployment therefore prioritises alarm correlation and specialist routing over faster detection. Pilot on two incident classes: correlation folds about 70% of alarms into single incidents, median time-to-RCA falls to 13 minutes, diagnosis accuracy on customer-confirmed truth is 74% with abstention on thin evidence, and 100% of actions are human-approved with audit records the customer's compliance team accepts. The contract commits to time-to-RCA and correlation thresholds by class — outcomes measured against the baseline — and explicitly does not commit to a generic accuracy percentage imported from another customer's deployment.

The quantitative spine to state out loud is:

$$\text{value}=(\text{baseline time-to-RCA}-\text{copilot time-to-RCA})\times\text{incidents}\times\text{cost per minute}$$

The contract arithmetic needs a baseline measured before the build, by incident class. Without it, any improvement claim — including impressive author-reported ones from other deployments — is unpriceable and unpromisable.

## Alternates

- Single generalist agent with one large prompt: simpler demo, worse domain depth, harder to govern per-domain access.
- Vendor SaaS with data egress: faster start, usually disqualified by residency and regulator constraints.
- Automation-first auto-remediation: dramatic claims, unacceptable blast radius and audit posture in regulated operations.

## Traps

- Promising another deployment's numbers (45-to-9 minutes, 94% accuracy) as your customer's outcome without their baseline.
- Building before measuring, then discovering the bottleneck was correlation or staffing, not the agent's reasoning.
- Secrets or customer data in prompts, logs or vendor telemetry; one compliance finding ends the deployment.
- Autonomy creep: approve-first quietly becoming act-first without per-action evidence and customer sign-off.
- No observability on the agent itself, so its failures during incidents are invisible to the customer's operations team.

## Follow-ups

**1. What do you measure before writing agent code?**
Time-to-RCA baseline by class, alert/correlation burden, specialist wait time, and where engineers lose minutes — the value story and contract depend on it.

**2. How do you handle the no-public-API constraint?**
Customer-hosted/private model layer, accuracy trade-off stated and replay-evaluated on their incidents; architecture keeps model choice replaceable.

**3. What autonomy do you allow?**
Read-only investigation, human-approved reversible remediation, per-action promotion only on customer-reviewed evidence, full audit and rollback.

**4. How do domain specialists beat one big prompt?**
Scoped retrieval over domain specs/runbooks, scoped tool permissions, routing by incident class — better accuracy, least privilege and clearer accountability.

**5. What do you refuse to promise?**
Imported accuracy percentages and MTTR numbers from other environments; commitments bind to their baseline, classes and thresholds.

**6. How does the customer know the copilot itself is healthy?**
Observability on the agent: investigation latency, abstention and error rates, tool failures, audit completeness — visible in their stack, alerting to their team.

## Closing

I would sell a measured outcome, not a model: baseline first, correlation and specialist routing where the minutes actually are, security and audit as features, human-approved reversible actions, and a contract written against the customer's own numbers.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Source (primary): Meesho engineering blog, Khoj.AI rigour and tiered remediation — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Source: Khushal Kumar, seed explainer post — https://lnkd.in/p/dtut_Run
- Source: Jagadish Pradhan, telecom NOC copilot deployment lessons (author-reported outcomes) — https://www.linkedin.com/posts/jagadish-pradhan-88301323_forwarddeployedengineer-devsecops-agenticai-activity-7535746660770074624-sig5
