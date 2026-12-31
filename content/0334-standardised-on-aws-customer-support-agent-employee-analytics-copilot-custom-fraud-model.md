---
title: 'Standardised on AWS: customer support agent, employee analytics copilot and a custom fraud model — which AWS AI services, in what composition, and what do you refuse to build?'
group: Latest — Dec 2026 update
order: 334
---

# Standardised on AWS: customer support agent, employee analytics copilot and a custom fraud model — which AWS AI services, in what composition, and what do you refuse to build?

> Category: AI PM / AWS AI service selection · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Triggered by a practitioner seed post (Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH) whose four-layer outline is broadly right but partial — AgentCore has 13 modular services in current AWS docs, not the 7 listed; fine-tuning is not SageMaker-only (Bedrock offers model customization and Custom Model Import); and SageMaker Model Monitor, Bedrock Agents Classic, Amazon Q Business and Q Developer IDE plugins are all closed to new customers, so none is a default recommendation for a new team. Current names: **AWS Quick** (renamed 2026-11-09; formerly Amazon Quick / Quick Suite, evolved from QuickSight, whose BI capability is now AWS Quick Sight) and **Amazon SageMaker AI** (renamed 2024-12-03; "Amazon SageMaker" now names the next-generation unified data/analytics/AI platform). Numbers below are labelled hypotheticals.

## Prompt

Your company is standardised on AWS and wants three things this year: (1) a customer-facing support agent, (2) an employee analytics copilot over internal data, and (3) a custom fraud model. Leadership asks for "the AWS AI stack". Which services do you pick for each job, how do they compose into one architecture, what do you explicitly refuse to build, and what evidence would make you change a layer later?

## Angle

The scored core is layer-and-user reasoning inside one cloud, not AWS-versus-Google-versus-Microsoft and not re-listing Bedrock-versus-AgentCore basics. The five named services are not five substitutes: AWS Quick is a ready-to-use employee surface, Kiro is a developer coding environment, Amazon Bedrock is managed foundation-model access, Bedrock AgentCore is a production agent runtime, and SageMaker AI is the custom-ML training/serving path. They stack. Candidates who pick one service for all three jobs, train a model where a catalogue model plus RAG suffices, or build a customer product inside an employee surface fail the question.

## Definitions first

- **Ready-to-use layer (no model to choose):** AWS Quick for business users (Quick Sight BI, Research, Flows, Automate, Index) and Kiro for developers (spec-driven agentic coding: prompt → requirements/design/tasks → code, docs, tests; IDE and CLI forms). Quick is the successor path for Amazon Q Business (closed to new customers 2026-07-31); Kiro succeeds the Q Developer IDE plugins (new sign-ups ended 2026-05-15, end of support 2027-04-30). Different Q products, different fates — do not merge them.
- **Build layer:** Amazon Bedrock — many foundation models (Amazon Nova, Anthropic Claude, Meta Llama and others) behind one API, serverless and pay-per-use, plus Knowledge Bases (managed RAG), Guardrails (denied topics, harmful-content and prompt-attack filters, PII filtering on inputs and outputs), model customization and Custom Model Import. Bedrock AgentCore runs production agents on any framework and any model, with 13 modular services in current docs: Harness, Runtime, Memory, Gateway, Identity, Code Interpreter, Browser, Observability, Payments, Evaluations, Optimization, Policy and Registry. New agents go to AgentCore; Bedrock Agents ("Agents Classic") closed to new customers 2026-07-30.
- **Host/train-yourself layer:** SageMaker AI for training, fine-tuning, registering and deploying your own models with the most managed experience; HyperPod for large-scale/nonstandard training; EC2/EKS/ECS self-managed for full control. Ownership rises as you descend: Quick/Kiro lowest, Bedrock low, AgentCore medium, SageMaker AI high.

## Model solution — key points

- **Assign by job and user, then compose.** Support agent (external customers, your product): Bedrock model + Knowledge Bases over help-centre/policy content + Guardrails, run on AgentCore (Runtime session isolation, Identity for customer auth, Gateway turning order/refund APIs into MCP tools, Policy for deterministic allow/deny, Memory, Observability/Evaluations). Employee analytics copilot (internal users, governed internal data): buy the surface — AWS Quick (Quick Sight + Research/Flows/Automate over Quick Index) — instead of building a BI copilot. Custom fraud model (labelled tabular data, calibration and latency matter): SageMaker AI training/serving, exposed as a tool the support/ops agents call through AgentCore Gateway. Developers building all of this: Kiro as the coding surface. One estate, five layers, no layer doing another layer's job.
- **Start most-managed, descend only on a named requirement.** AWS's own decision guide layers assistants → build apps/agents → host/customize/train, and advises deciding per workload. Every descent must cite the forcing requirement: model not in the Bedrock catalogue, data-residency/Region gap, sustained-volume unit cost, latency ceiling, or a genuinely custom model (fraud). "More control" without a requirement is an ops bill, not a strategy.
- **Fine-tuning boundary, stated precisely.** Bedrock customization/Custom Model Import covers adapting or importing a model while staying managed; SageMaker AI is the deeper-control path (own training code, feature pipelines, endpoint/inference configuration, model registry). The fraud model is SageMaker not because "fine-tuning lives there" — it does not, exclusively — but because it is a custom supervised model on proprietary labelled data needing calibration, thresholding and low-latency scoring.
- **Cost meters differ per layer; compare on cost per outcome.** Bedrock on-demand is per-token with no idle cost; SageMaker endpoints bill instance-hours whether traffic comes or not; Quick/Kiro are per-user productivity surfaces; AgentCore adds runtime/tool/observability meters. The selection question is therefore traffic-shape-dependent: spiky/low volume favours per-token, sustained high volume can favour provisioned/endpoint capacity. Price each layer in its own meter, then roll up to cost per resolved conversation, per analyst-question answered, per fraud decision.
- **Identity, data and policy are the composition seams.** Employee identity (Quick, internal SSO, row-level BI permissions) must never be reused as customer identity (AgentCore Identity with your IdP, per-customer authorisation at the Gateway/Policy layer). Knowledge Bases inherit source ACLs; Guardrails screen both directions; AgentCore Policy gives deterministic rules (Cedar-compatible) where a prompt instruction is not a control. Regulated data is not by itself a Bedrock-versus-SageMaker selector — Bedrock is used in regulated settings with controls; the selectors are residency, model availability, latency, cost shape and ops capacity.
- **Refuse-to-build list, said out loud.** Refuse: a home-grown employee BI copilot (Quick exists); a home-grown agent runtime/session/memory/policy stack (AgentCore exists); training or fine-tuning a foundation model for support before catalogue model + RAG + Guardrails has failed an eval; a custom coding agent for the team (Kiro exists); and any new build on closed-to-new-customer surfaces (Agents Classic, Q Business, Q Developer IDE, SageMaker Model Monitor/Clarify/Debugger for new teams). Each refusal names what you buy instead and what trigger would reopen it.
- **Exit and reversal triggers per layer.** Model swap inside Bedrock is cheap (one API); leaving AgentCore means re-homing runtime/memory/policy — keep agent logic framework-portable and tools behind Gateway/MCP so the exit stays real. SageMaker fraud model: keep training data, features and evaluation harness cloud-portable even if serving is native. Quick: dashboards/data survive renames (AWS kept them unchanged through QuickSight → Quick Suite → AWS Quick), but workflow automations are the lock-in to inventory. Write the trigger metrics now: cost per outcome, p95 latency, eval pass rate, Region/model gaps.

$$ \text{cost per resolved conversation} = \frac{\text{tokens} \times \text{price/token} + \text{retrieval} + \text{runtime} + \text{human handoffs}}{\text{conversations resolved without reopen}} $$

$$ V^{*} = \frac{F_{\text{endpoint}}}{\,p_{\text{managed/req}} - c_{\text{marginal/req}}\,} \qquad \text{choose endpoint capacity only if sustained volume } V > V^{*} $$

## Diagram

```text
Employees ----> AWS Quick (Quick Sight / Research / Flows / Automate)
Developers ---> Kiro (spec-driven coding: spec -> code + tests)
Customers ----> Support agent on AgentCore
                   Runtime + Identity + Memory + Policy + Observability
                   Gateway (MCP tools) ----> order / refund APIs
                   Model: Bedrock (catalogue FM + Knowledge Bases + Guardrails)
                   Tool:  fraud score ----> SageMaker AI endpoint
Custom ML -----> SageMaker AI (train / register / deploy fraud model)
Refuse to build: own BI copilot, own agent runtime, own coding agent,
                 foundation model for support, anything on closed surfaces
```

## Worked example

Hypothetical, labelled: support handles 100k conversations/month. Catalogue model + Knowledge Bases resolves 55% without a human at an all-in \$0.42/resolved conversation (tokens, retrieval, AgentCore runtime); a fine-tuned model proposal promises 58% but adds training/endpoint fixed cost and an MLOps owner — break-even needs the 3-point lift to survive eval on real tickets, not a vendor demo, so phase 1 ships managed and banks the eval set. Employee analytics: 800 employees × Quick seats versus a 2-engineer-year custom copilot build plus semantic-layer maintenance — buy, and spend the engineers on data quality Quick Index consumes. Fraud: 40M scoring requests/month sustained; a SageMaker endpoint fleet at a hypothetical \$6k/month fixed versus per-request managed scoring at \$0.0004/request = \$16k/month — sustained volume crosses $V^{*}$, so the endpoint wins on meter shape alone, before calibration/latency arguments. Same company, three different answers, because the jobs sit at three different layers.

## Alternates

- **All-managed, no SageMaker:** fraud as rules + Bedrock-classified signals. Cheaper to start; fails when labelled-data performance, calibration and per-decision cost at sustained volume dominate — name the volume/accuracy trigger that flips it.
- **Self-host the agent/model layer (EKS/vLLM, own runtime):** maximum control and portability; you now own GPU capacity, session isolation, memory, policy and observability that AgentCore/Bedrock were selling you. Justified by a named residency, model or unit-cost requirement, not by taste.

## Traps

- Picking one "winner" service for all three jobs — the layers compose; substitution is the error being tested.
- Building the customer agent inside the employee surface (Quick), or the employee copilot as a bespoke Bedrock app — layer confusion in both directions.
- "Fine-tuning means SageMaker" — Bedrock customization and Custom Model Import exist; argue the boundary, don't assert a false split.
- Recommending closed-to-new-customer defaults: Agents Classic, Q Business, Q Developer IDE plugins, SageMaker Model Monitor for a new team.
- Stale names: "Amazon Quick Suite" / standalone "QuickSight" / "SageMaker" for the ML service (it is SageMaker AI; SageMaker is now the unified platform) / "Agent Core".
- Using regulated/PHI data as the Bedrock-versus-SageMaker selector, or quoting a partial AgentCore list (7) as complete (13 in current docs).

## Follow-ups

- Support volume triples and becomes flat 24×7. Which layer's meter flips first, and what do you renegotiate? — Pointer: per-token vs provisioned/endpoint break-even $V^{*}$; re-price cost per resolved conversation, not tokens.
- Legal requires EU-only data residency and your chosen model is not in that Region. Options? — Pointer: cross-Region inference trade-offs, model substitution inside Bedrock, SageMaker/self-host descent with the requirement named.
- The fraud team wants the support agent to explain declines. How does the composition change? — Pointer: fraud score + reason codes as a Gateway tool, Policy on what may be disclosed, Guardrails, audit trail in Observability.
- Employees start pasting customer data into the analytics copilot. What breaks? — Pointer: Quick Index/ACL scope, DLP, identity separation between employee and customer surfaces, policy not prompts.
- A vendor offers one platform for all three jobs at a discount. Your test? — Pointer: layer-by-layer fit, exit cost per layer, refuse-list discipline, cost per outcome per job.
- When would you move the support agent off AgentCore to your own containers? — Pointer: named requirement (runtime control, cost at scale, portability), what you must rebuild (isolation, memory, identity, policy, evals), migration path.

## Rubric (/100)

- Layer/user assignment for all three jobs + composition: 30
- Start-managed descent logic with named forcing requirements: 15
- Cost meters per layer and cost-per-outcome / break-even maths: 15
- Identity/data/policy seams; employee vs customer separation: 15
- Refuse-to-build list and closed-surface avoidance: 15
- Current names/facts (AWS Quick, SageMaker AI, AgentCore 13, fine-tuning boundary): 10

## Closing

There is no single AWS AI service to choose; there is a stack to compose. Buy the employee and developer surfaces, build the customer agent on managed models plus a production agent runtime, reserve custom ML for the job that is actually custom — and write down what you refused to build and what evidence would reopen each layer.

## Sources

- Seed trigger: Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH — four-layer outline corrected/extended as labelled (partial AgentCore list, fine-tuning split, closed surfaces).
- Primary: AWS Decision Guide, Choosing a generative AI service (updated 2026-11-14). https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html
- Primary: Amazon Bedrock AgentCore overview (13 modular services). https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- Primary: AWS Quick rename (2026-11-09) and What is AWS Quick. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick · https://docs.aws.amazon.com/quick/latest/userguide/what-is.html
- Primary: next-generation Amazon SageMaker / SageMaker AI rename; SageMaker AI feature lifecycle. https://aws.amazon.com/blogs/aws/introducing-the-next-generation-of-amazon-sagemaker-the-center-for-all-your-data-analytics-and-ai/ · https://aws.amazon.com/sagemaker/ai/features
- Paired question: [layer-confusion migration](0335-customer-agent-inside-employee-bi-surface-custom-model-where-catalogue-sufficed-layer-confusion-migration.html) · Nearest existing: [cloud deployment choice (PM lens)](0031-cloud-deployment-choice-pm-lens.html), [prompting vs RAG vs fine-tuning vs agent](0111-prompting-vs-rag-vs-fine-tuning-vs-agent.html), [multi-tenant BI copilot](0268-design-a-multi-tenant-bi-copilot-for-10-000-users-over-a-petabyte-warehouse.html)
