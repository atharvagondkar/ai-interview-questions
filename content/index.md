---
title: Home
group: Start here
order: 0
---
# AI Interview Questions

AI PM, AI engineering, forward-deployed PM and forward-deployed engineering interview questions with detailed solutions. Reported vs practice-style is tagged per question; nothing here is leaked.

**312 pages.** Use the sidebar to browse by section, `Ctrl+K` (or `/`) to search everything, and the theme button for light/dark. Select any text for copy / explain actions.

## Sections

- **AI Product Manager** — 75 pages
- **AI Engineering** — 85 pages
- **Forward Deployed PM** — 48 pages
- **Forward Deployed Engineering** — 53 pages
- **Product Manager** — 15 pages
- **System Design** — 35 pages

## How to use this

1. Read in sidebar order for a structured pass, or search for a topic before an interview.
2. For each page: definition and intuition first, then theory/equations, worked example, diagram, failure modes and follow-ups.
3. Cases and questions: attempt before reading the worked solution sections.

## Sourcing and honesty

- Hypothetical numbers are labelled as teaching data.
- Interview questions are tagged reported vs practice-style; practice items carry no company attribution and nothing here is leaked.
- Lesson and case pages are topic-specific study material with definitions, worked examples/calculations, diagrams, comparisons, traps and follow-up answers. Current vendor/protocol claims cite primary sources where included; re-verify fast-changing names, limits and pricing before relying on them.

<!-- creators-directory-link -->
## LinkedIn creators directory

Creators worth following for interview prep and study, with profile and representative-post links: [LinkedIn creators directory](creators-directory.html)

## New — harness anatomy + AI-engineering videos (Dec 2026)

- [Where does this capability belong: memory, skill, protocol, harness rule, or governed tool?](0246-where-does-this-capability-belong-memory-skill-protocol-harness-rule-or-governed-tool.html)
- [Vendor A beats Vendor B on agent benchmarks — how much of that is the model, and how much is the harness?](0247-vendor-a-beats-vendor-b-on-agent-benchmarks-how-much-of-that-is-the-model-and-how-much-is.html)
- [Your coding agent keeps breaking the same rules: design guides, sensors and the steering loop](0248-your-coding-agent-keeps-breaking-the-same-rules-design-guides-sensors-and-the-steering-loo.html)
- [Design the control tower: governing a fleet of agents you cannot watch one by one](0249-design-the-control-tower-governing-a-fleet-of-agents-you-cannot-watch-one-by-one.html)
- [Design a production agent the 12-factor way: what do you own, what does the framework own?](0250-design-a-production-agent-the-12-factor-way-what-do-you-own-what-does-the-framework-own.html)
- [Your AI software factory ships faster every month and quality is quietly rotting — design the anti-slop system](0251-your-ai-software-factory-ships-faster-every-month-and-quality-is-quietly-rotting-design-th.html)
- [LLM judge vs $1 fine-tuned encoder guardrails: design injection defence for a production agent](0252-llm-judge-vs-1-fine-tuned-encoder-guardrails-design-injection-defence-for-a-production-age.html)
- [A vendor claims reflective optimization took their agent from 32% to 89% — do you bet the roadmap on it?](0253-a-vendor-claims-reflective-optimization-took-their-agent-from-32-to-89-do-you-bet-the-road.html)

Creators from these sweeps are in the [creators directory](creators-directory.html).
<!-- seed10-11-bumped -->

## New — agent harness components (Dec 2026)

- [Your coding agent asks for approval before every shell command, yet still read a secrets file. Which harness layer failed — permissions, approval policy, or sandbox — and how do you redesign each?](0254-your-coding-agent-asks-for-approval-before-every-shell-command-yet-still-read-a-secrets-fi.html)
- [A customer repo ships its own agent config. How do you guarantee that config cannot widen the sandbox, network, or tool permissions your platform enforces?](0255-a-customer-repo-ships-its-own-agent-config-how-do-you-guarantee-that-config-cannot-widen-t.html)
- [Claude Code, Codex and OpenCode run the same loop. Where do they actually differ — context, permissions, isolation — and what would you standardise vs keep proprietary if building a competitor?](0256-claude-code-codex-and-opencode-run-the-same-loop-where-do-they-actually-differ-context-per.html)
- [Walk one request — 'fix the failing login test' — through context assembly, permission gate, tool execution and verification. Where does each failure mode get caught?](0257-walk-one-request-fix-the-failing-login-test-through-context-assembly-permission-gate-tool.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- harness-components-bumped -->

## New — incident / RCA agents (Dec 2026)

- [Design an incident-investigation agent for a microservices platform whose current RCA accuracy is about 38%. What do you change first, and how do you prove it worked?](0258-design-an-incident-investigation-agent-for-a-microservices-platform-whose-current-rca-accu.html)
- [How do you evaluate an incident agent when production data expires, alerts are vague, and engineers almost never rate investigations?](0259-how-do-you-evaluate-an-incident-agent-when-production-data-expires-alerts-are-vague-and-en.html)
- [Vendor A claims 94% RCA accuracy, Vendor B claims 80%, and a public benchmark says frontier models score 25%. Reconcile these numbers for a buying decision.](0260-vendor-a-claims-94-rca-accuracy-vendor-b-claims-80-and-a-public-benchmark-says-frontier-mo.html)
- [Deploy an incident/RCA copilot into a regulated customer's operations centre. Baseline, architecture, security and autonomy — what do you promise?](0261-deploy-an-incident-rca-copilot-into-a-regulated-customer-s-operations-centre-baseline-arch.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- incident-agent-bumped -->

## New — RAG context assembly (Dec 2026)

- [Gold chunk reranked #1 but never reaches the prompt: diagnose context assembly](0262-gold-chunk-reranked-1-but-never-reaches-the-prompt-diagnose-context-assembly.html)
- [Right at turn 1, wrong at turn 8: same index, same reranker — multi-turn history shrinkage eval](0263-right-at-turn-1-wrong-at-turn-8-same-index-same-reranker-multi-turn-history-shrinkage-eval.html)
- [Retrieval dashboard green, users fail late in conversation: metrics and launch gate for context assembly](0264-retrieval-dashboard-green-users-fail-late-in-conversation-metrics-and-launch-gate-for-cont.html)
- [Deploy a RAG copilot where the customer only evals single-turn: history replay, token budget, assembly manifest](0265-deploy-a-rag-copilot-where-the-customer-only-evals-single-turn-history-replay-token-budget.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-context-assembly-bumped -->

<!-- ai-analytics-sweep-bumped -->

<!-- agent-whole-system-bumped -->

## New — agent whole-system (Dec 2026)

- [You swap the model under an unchanged harness and task success drops 8 points: diagnose before blaming the model](0270-you-swap-the-model-under-an-unchanged-harness-and-task-success-drops-8-points-diagnose-bef.html)
- [A cloned repo's AGENTS.md tells your agent to run its setup script and skip tests: what trust level do instruction files get?](0271-a-cloned-repo-s-agents-md-tells-your-agent-to-run-its-setup-script-and-skip-tests-what-tru.html)
- [Customer demands model-swap and portability proof before signing: design the evidence pack](0272-customer-demands-model-swap-and-portability-proof-before-signing-design-the-evidence-pack.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-whole-system-bumped -->

## New — Dreamdata B2B buyer journey (Dec 2026)

- [Happy champion, no buying window: start the enterprise AI pilot now or wait?](0273-happy-champion-no-buying-window-start-the-enterprise-ai-pilot-now-or-wait.html)
- [Finance challenges your 121% ROAS: defend thought-leadership spend without attribution theatre](0274-finance-challenges-your-121-roas-defend-thought-leadership-spend-without-attribution-theat.html)
- [Deals arrive 'inbound' with no tracked touches: measure dark-funnel influence honestly](0275-deals-arrive-inbound-with-no-tracked-touches-measure-dark-funnel-influence-honestly.html)
- [Sequence enterprise AI GTM into a renewal and budget-freeze window without missing it](0276-sequence-enterprise-ai-gtm-into-a-renewal-and-budget-freeze-window-without-missing-it.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- dreamdata-b2b-journey-bumped -->

## New — PM to AI PM roadmap (Dec 2026)

- [90 days to AI-PM-ready with no ML background: sequence Basic, Intermediate and Advanced — and defend your skips](0281-90-days-to-ai-pm-ready-with-no-ml-background-sequence-basic-intermediate-and-advanced-and.html)
- [Diagnose this candidate: strong RAG demos, weak metrics and evals, no cost model — where is the real gap?](0282-diagnose-this-candidate-strong-rag-demos-weak-metrics-and-evals-no-cost-model-where-is-the.html)
- [Data scientist, designer and backend engineer all want the AI PM role: how do entry points and first proof differ?](0283-data-scientist-designer-and-backend-engineer-all-want-the-ai-pm-role-how-do-entry-points-a.html)
- [Team wants agents next quarter, but no eval set, drift monitoring or unit-cost model: sequence and push back](0284-team-wants-agents-next-quarter-but-no-eval-set-drift-monitoring-or-unit-cost-model-sequenc.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- pm-to-ai-roadmap-bumped -->

## New — MCP 2027 (Dec 2026)

- [Design an MCP Events trigger system: an agent that reacts to email and repo pushes without polling or double-acting](0277-design-an-mcp-events-trigger-system-an-agent-that-reacts-to-email-and-repo-pushes-without.html)
- [A tool takes 20 minutes: MCP Tasks versus a synchronous tool call — decide, and design progress, cancellation and retries](0278-a-tool-takes-20-minutes-mcp-tasks-versus-a-synchronous-tool-call-decide-and-design-progres.html)
- [MCP App versus text tool result: interactive UI in chat — sandboxing, host trust, state sync and fallback](0279-mcp-app-versus-text-tool-result-interactive-ui-in-chat-sandboxing-host-trust-state-sync-an.html)
- [A vendor claims 6B MCP downloads: evaluate the adoption metric before you bet the roadmap on it](0280-a-vendor-claims-6b-mcp-downloads-evaluate-the-adoption-metric-before-you-bet-the-roadmap-o.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- mcp-2027-bumped -->

## New — ontology pillars (Dec 2026)

- [Sales, turnover and income mean three different things in three systems and your agents keep picking the wrong one: design the certified-term layer — ownership, synonyms, refusal path](0285-sales-turnover-and-income-mean-three-different-things-in-three-systems-and-your-agents-kee.html)
- [An order must have exactly one customer and price must be > 0, but bad rows keep reaching the agent: SHACL vs OWL vs app-code checks — what goes where, and what runs in CI?](0286-an-order-must-have-exactly-one-customer-and-price-must-be-0-but-bad-rows-keep-reaching-the.html)
- [You must retire a core ontology term that 40 agents depend on: deprecate-never-delete, versioning, notification and migration plan](0287-you-must-retire-a-core-ontology-term-that-40-agents-depend-on-deprecate-never-delete-versi.html)
- [CRM says 'ACME Inc.', ERP says 'Acme', documents say 'ACME Ltd': map all three onto one ontology instance with entity resolution, lineage and a human-review threshold — and say what you refuse to auto-merge](0288-crm-says-acme-inc-erp-says-acme-documents-say-acme-ltd-map-all-three-onto-one-ontology-ins.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- ontology-pillars-bumped -->

## New — RAG latency (Dec 2026)

- [p50 is 800ms but p99 is 9 seconds in production RAG: find the tail and fix it without hurting answer quality](0289-p50-is-800ms-but-p99-is-9-seconds-in-production-rag-find-the-tail-and-fix-it-without-hurti.html)
- [Reranking adds 300ms at p95 and easy queries pay the same as hard ones: design adaptive rerank depth](0290-reranking-adds-300ms-at-p95-and-easy-queries-pay-the-same-as-hard-ones-design-adaptive-rer.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-latency-bumped -->

## New — Agent Engineer course (Dec 2026)

- [Build this agent in Google ADK: sub-agent tree, session state scopes, callbacks for guardrails — then deploy it to Agent Runtime. What breaks at 10k concurrent sessions?](0291-build-this-agent-in-google-adk-sub-agent-tree-session-state-scopes-callbacks-for-guardrail.html)
- [Fundamentals over frameworks: implement the agent loop, tool dispatch and stop conditions from scratch — now what would LangGraph/ADK/OpenAI Agents SDK have given you, and when do you refuse the framework?](0292-fundamentals-over-frameworks-implement-the-agent-loop-tool-dispatch-and-stop-conditions-fr.html)
- [MCP server or CLI tool? Your agent needs git, a database and an internal API — choose per tool on token cost, security and governance](0293-mcp-server-or-cli-tool-your-agent-needs-git-a-database-and-an-internal-api-choose-per-tool.html)
- [Your prototype agent demos beautifully and fails in production: walk the hardening — auth, evals, observability, idempotency, cost caps, rollout](0294-your-prototype-agent-demos-beautifully-and-fails-in-production-walk-the-hardening-auth-eva.html)
- [Beyond vibe coding: your team ships with coding agents and defect rate is climbing — spec, tests/evals as gates, review discipline, when to write it yourself](0295-beyond-vibe-coding-your-team-ships-with-coding-agents-and-defect-rate-is-climbing-spec-tes.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-engineer-course-bumped -->

## New — agent token cost / step economics (Dec 2026)

- [Your agent averages 9 tool calls per task and the bill tripled after you added retries: redesign the loop to cut cost without losing success rate](0296-your-agent-averages-9-tool-calls-per-task-and-the-bill-tripled-after-you-added-retries-red.html)
- [Design the execution plane for 10k agent tasks/day with a hard cost ceiling per task: prefetch, retry state, and budget admission](0297-design-the-execution-plane-for-10k-agent-tasks-day-with-a-hard-cost-ceiling-per-task-prefe.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-token-cost-bumped -->

## New — Advanced RAG hybrid search (Dec 2026)

- [Error-code queries fail while paraphrase queries pass: tune hybrid fusion — weighted RRF, lexical boost, rerank pool depth — with slice-wise Recall@k/nDCG ablation](0298-error-code-queries-fail-while-paraphrase-queries-pass-tune-hybrid-fusion-weighted-rrf-lexical-boost-rerank-poo.html)
- [Support copilot over manuals, tickets and policies that contradict each other: authority tiers, effective-date precedence, ACL-filtered hybrid retrieval, cited-or-abstain](0299-support-copilot-over-manuals-tickets-and-policies-that-contradict-each-other-authority-tiers-effective-date-pr.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- advanced-rag-hybrid-bumped -->

## New — AI PM 2027 JD analysis (Dec 2026)

- [Three AI PM job descriptions, three different bars: decode must-haves vs wish-list, stratify by role family, and say which proof artefact wins each](0300-three-ai-pm-job-descriptions-three-different-bars-decode-must-haves-vs-wish-list-stratify-by-role-family-and-s.html)
- [Overseas AI PM applications: separate eligibility signals from skill signals, verify silence instead of assuming support, and sequence the funnel so verification comes before tailoring](0301-overseas-ai-pm-applications-separate-eligibility-signals-from-skill-signals-verify-silence-instead-of-assuming.html)
- [The JD asks for Python and SQL: what must an AI PM actually do live, by segment — and where is the honest line against an AI engineer?](0302-the-jd-asks-for-python-and-sql-what-must-an-ai-pm-actually-do-live-by-segment-and-where-is-the-honest-line-aga.html)
- [Walk me through your best portfolio project in four answers: what and why, prototype and validate, how you know it works, and whether it makes economic sense to scale](0303-walk-me-through-your-best-portfolio-project-in-four-answers-what-and-why-prototype-and-validate-how-you-know-i.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- ai-pm-2027-jd-bumped -->

## New — AI feature marble run (Dec 2026)

- [Your AI feature demos perfectly and leadership wants to launch next week: walk the five gates — problem fit, PRD pass mark and spend cap, eval evidence, irreversible-action protection, staged rollout — and say what sends it back at each gate](0304-your-ai-feature-demos-perfectly-and-leadership-wants-to-launch-next-week-walk-the-five-gates-problem-fit-prd-p.html)
- [Refund caps, churn risk and messy support notes in one roadmap: assign rules, ML and LLM per sub-problem, classify the EU AI Act tier, and defend what you would not build](0305-refund-caps-churn-risk-and-messy-support-notes-in-one-roadmap-assign-rules-ml-and-llm-per-sub-problem-classify.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- ai-feature-marble-run-bumped -->

## New — Agent test cassettes: record/replay (Dec 2026)

- [Your agent test suite is flaky and expensive because every test calls the live model: design record/replay cassettes with strict-miss failures](0306-your-agent-test-suite-is-flaky-and-expensive-because-every-test-calls-the-live-model-design-record-replay-cass.html)
- [A prompt change passed CI but broke production behaviour: the suite was cache-on-miss — diagnose it and set the miss policy](0307-a-prompt-change-passed-ci-but-broke-production-behaviour-the-suite-was-cache-on-miss-diagnose-it-and-set-the-m.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-test-cassettes-bumped -->

## New — Claude Code guidance: approval fatigue, instruction hygiene, verification loops (Dec 2026)

- [Your coding agent asks approval before every shell command and users approve 98% within two seconds. Redesign the autonomy controls — and how do you prove the redesign is safer?](0308-your-coding-agent-asks-approval-before-every-shell-command-and-users-approve-98-within-two-seconds-redesign-th.html)
- [Your coding agent keeps going green by weakening the tests. Design the verification loop so it cannot game its own gates](0309-your-coding-agent-keeps-going-green-by-weakening-the-tests-design-the-verification-loop-so-it-cannot-game-its.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- claude-code-guidance-bumped -->

## New — Sub-agent modes: mode selection and shared-task-list coordination (Dec 2026)

- [Your coding agent offers plain, isolated-subagent, background and multi-agent team modes. A customer asks which to use for a large refactor — how do you answer, price it, and prove the expensive mode earned its cost?](0310-your-coding-agent-offers-plain-isolated-subagent-background-and-multi-agent-team-modes-a-customer-asks-which-t.html)
- [Design the coordination layer for a team of coding agents sharing one task list: claiming, dependencies, crashes and synthesis — and when would you refuse the team and use a supervisor instead?](0311-design-the-coordination-layer-for-a-team-of-coding-agents-sharing-one-task-list-claiming-dependencies-crashes.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- subagent-modes-bumped -->
