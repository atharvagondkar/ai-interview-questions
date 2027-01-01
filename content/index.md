---
title: Home
group: Start here
order: 0
---
# AI Interview Questions

AI PM, AI engineering, forward-deployed PM and forward-deployed engineering interview questions with detailed solutions. Reported vs practice-style is tagged per question; nothing here is leaked.

**330 pages.** Use the sidebar to browse by section, `Ctrl+K` (or `/`) to search everything, and the theme button for light/dark. Select any text for copy / explain actions.

## Sections

- **AI Product Manager** — 77 pages
- **AI Engineering** — 94 pages
- **Forward Deployed PM** — 49 pages
- **Forward Deployed Engineering** — 53 pages
- **Product Manager** — 19 pages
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

## New — RAG how it works: triad as launch evidence, citation audit, chunking evaluation (Dec 2026)

- [Every answer has citations, but an audit finds a third don't support the claim: design citation verification and the failure policy](0312-every-answer-has-citations-but-an-audit-finds-a-third-don-t-support-the-claim-design-citation-verification-and.html)
- [You halved chunk size and Recall@k went up, but answer quality went down: diagnose and design the chunking evaluation](0313-you-halved-chunk-size-and-recall-k-went-up-but-answer-quality-went-down-diagnose-and-design-the-chunking-evalu.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-how-it-works-bumped -->

## New — PM frameworks: HEART/GSM metrics choice, RICE/Kano override defence (Dec 2026)

- [RICE ranks a delight feature first, Kano says a reliability fix is a must-be, and an exec's pet feature jumps the queue: defend your roadmap and your overrides](0314-rice-ranks-a-delight-feature-first-kano-says-a-reliability-fix-is-a-must-be-and-an-exec-s-pet-feature-jumps-th.html)
- [Define success for a feature that will not move the North Star: choose between HEART, Goals–Signals–Metrics, funnel and AARRR framing and defend the guardrails](0315-define-success-for-a-feature-that-will-not-move-the-north-star-choose-between-heart-goals-signals-metrics-funn.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- pm-frameworks-bumped -->

## New — LangChain vs LangGraph post-1.0 layering (Dec 2026)

- [Your team says we use LangChain not LangGraph because we don't need HITL or checkpointing yet: what's wrong with that sentence, and what do you actually decide?](0316-your-team-says-we-use-langchain-not-langgraph-because-we-don-t-need-hitl-or-checkpointing-yet-what-s-wrong-wit.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- langchain-vs-langgraph-bumped -->

## New — RAG chunking experiments: equal-budget benchmarks and semantic fragmentation guardrails (Dec 2026)

- [Your chunking benchmark fixed top-2 for every strategy: redesign it as an equal-budget comparison that can actually rank chunkers](0317-your-chunking-benchmark-fixed-top-2-for-every-strategy-redesign-it-as-an-equal-budget-comparison-that-can-actu.html)
- [Semantic chunking fragmented your policy corpus into 40-token shards: diagnose the threshold failure and ship guardrails](0318-semantic-chunking-fragmented-your-policy-corpus-into-40-token-shards-diagnose-the-threshold-failure-and-ship-g.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- rag-chunking-experiment-bumped -->

## New — Product sense: building it deliberately, 90-day practice system, intuition vs A/B test (Dec 2026)

- [You have 90 days and no mentor: design a deliberate-practice system to build your own product sense — reps, feedback sources and how you would know it is working](0319-you-have-90-days-and-no-mentor-design-a-deliberate-practice-system-to-build-your-own-product-sense-reps-feedba.html)
- [Your product intuition says ship it, the A/B test says kill it: walk through how you decide, and what you record so the next call is better](0320-your-product-intuition-says-ship-it-the-a-b-test-says-kill-it-walk-through-how-you-decide-and-what-you-record.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- product-sense-bumped -->

## New — Applied-AI study list: citation fidelity, codebase context, AlphaEvolve search, network fraud, voice vendor (Dec 2026)

- [Your answer engine's citations look right but 8% don't support the claim: metrics, launch gate and publisher fallout](0321-your-answer-engine-s-citations-look-right-but-8-don-t-support-the-claim-metrics-launch-gate-and-publisher-fall.html)
- [Design Cursor-style codebase context for a 2M-file monorepo: indexing, freshness, Tab vs agent latency and privacy](0322-design-cursor-style-codebase-context-for-a-2m-file-monorepo-indexing-freshness-tab-vs-agent-latency-and-privac.html)
- [AlphaEvolve-style search for your optimisation problem: design the evaluator, population management and stopping rule — and when it beats fine-tuning](0323-alphaevolve-style-search-for-your-optimisation-problem-design-the-evaluator-population-management-and-stopping.html)
- [Stripe-style network fraud signals vs your own model: build, buy or partner — false-positive pricing and label-delay handling](0324-stripe-style-network-fraud-signals-vs-your-own-model-build-buy-partner-false-positive-pricing-and-label-delay-h.html)
- [A voice vendor claims 300ms TTS with cloning: evaluation plan, consent and abuse controls, and build-vs-buy maths](0325-a-voice-vendor-claims-300ms-tts-with-cloning-evaluation-plan-consent-and-abuse-controls-and-build-vs-buy-maths.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- applied-ai-study-list-bumped -->

## New — Reranker threshold: negative-score empty context, calibrated-score claim (Dec 2026)

- [The correct document reranks #1 with a negative score and your fixed threshold returns empty context: diagnose score semantics and redesign the filter](0326-correct-document-reranks-first-negative-score-fixed-threshold-empty-context-diagnose-and-redesign.html)
- [A vendor claims calibrated reranker scores — 0.7 means 70%: validate the claim on your corpus and set the answer/abstain policy](0327-vendor-claims-calibrated-reranker-scores-0-7-means-70-percent-validate-on-your-corpus-answer-abstain.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- reranker-threshold-bumped -->

## New — Agent substrate: 100k idle sessions, VM snapshot vs checkpoint (Dec 2026)

- [Design a platform hosting 100,000 coding-agent sessions that are idle 95% of the time: density, hibernation, wake latency and cost per session-day](0328-design-a-platform-hosting-100000-coding-agent-sessions-idle-95-percent-density-hibernation-wake-cost.html)
- [Snapshot the whole VM vs checkpoint agent state: what each preserves and loses, and which do you ship?](0329-snapshot-the-whole-vm-vs-checkpoint-agent-state-what-each-preserves-and-loses-which-do-you-ship.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-substrate-bumped -->

## New — Embedding migration: 0063 provenance updated, no new question (Dec 2026)

- [Embedding model migration (provenance updated to reported-claimed; company unverified)](0063-embedding-model-migration.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- embedding-migration-bumped -->

## New — Grading methods: 0 new questions, saturated - existing eval questions cross-linked (Dec 2026)

Grading-methods sweep (2026-12-30, seed Anurag Karuparti): 0 new pages/questions — saturated. Exact/deterministic-first grading, judge-bias catalogue, pairwise order-swap with flip-rate reporting, trajectory grading and human-gold kappa calibration are already taught on the existing pages below; page count unchanged.

- [How do evals actually work?](0011-how-do-evals-actually-work.html)
- [Calibrate an LLM judge before trusting it in production](0205-calibrate-an-llm-judge-before-trusting-it-in-production.html)
- [Pairwise or pointwise: design a judge that resists position and verbosity bias](0206-pairwise-or-pointwise-design-a-judge-that-resists-position-and-verbosity-bias.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- grading-methods-bumped -->

## New — Agent sprawl: 40 departmental agents, front door or one agent (Dec 2026)

Agent-sprawl sweep (2026-12-30, seed Patrick Combe): two practice-style questions (company —; the seed is a pattern post, not a reported interview question, and nothing is attributed to Vercel/Sierra/Pinecone as asked-at). Patterns 1–2 of the seed image are not reconstructed.

- [Your company has 40 departmental agents and employees don't know which one to ask. Front door, one agent, or neither — and how do you prove it worked?](0330-your-company-has-40-departmental-agents-and-employees-dont-know-which-to-ask-front-door-or-one-agent.html)
- [Design the front door for 40 specialist agents: routing, context handoff and permissions — and when would you replace it with one agent loading skills dynamically?](0331-design-the-front-door-for-40-specialist-agents-routing-context-handoff-permissions-vs-one-agent.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- agent-sprawl-bumped -->

## New — Admission waist: code cheap, proof expensive (Dec 2026)

- [Your agents generate 10× the pull requests, review wait has tripled, and leadership wants no-review merges — design the admission waist](0332-agents-generate-10x-pull-requests-review-wait-tripled-no-review-merges-design-the-admission-waist.html)
- [A vendor wants to charge per verified outcome for agent work — define the outcome, the evidence that admits it, and who pays when admitted work is reverted](0333-vendor-charges-per-verified-outcome-define-outcome-evidence-and-who-pays-when-admitted-work-is-reverted.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- admission-waist-bumped -->

## New — AWS AI stack: choosing inside AWS, layer confusion (Dec 2026)

AWS AI stack sweep (2026-12-30, seed Alok Sharan): two practice-style questions (company —; within-AWS layer/user selection and migration, not hyperscaler comparison). Creators directory unchanged in this sweep.

- [Standardised on AWS: customer support agent, employee analytics copilot and a custom fraud model — which AWS AI services, in what composition, and what do you refuse to build?](0334-standardised-on-aws-customer-support-agent-employee-analytics-copilot-custom-fraud-model.html)
- [Your team built the customer-facing agent inside the employee BI surface and trained a custom model where a catalogue model sufficed — diagnose the layer confusion and migrate without downtime](0335-customer-agent-inside-employee-bi-surface-custom-model-where-catalogue-sufficed-layer-confusion-migration.html)
<!-- aws-ai-stack-bumped -->

## New — AI system-design topics: speculative decoding diagnosis (Dec 2026)

AI SD 12-topics sweep (2026-12-31, seed Rohit Jain; 30k claim unverified, sweetcodey promo flagged): one practice-style question (company —; acceptance collapse vs batch-size crossover under load). Creators directory unchanged in this Interview-only sweep.

- [Speculative decoding made staging faster and production p95 worse: diagnose acceptance collapse under load](0336-speculative-decoding-made-staging-faster-production-p95-worse-diagnose-acceptance-collapse-under-load.html)
<!-- ai-sd-12-topics-interview-bumped -->

## New — Microsoft Foundry: platform composition, Teams governance migration (Dec 2026)

Microsoft Foundry sweep (2026-12-31, seed Anurag Karuparti; newsletter subscriber claim unverified): two practice-style questions (company —; GA core vs preview shell and the Agent 365 boundary, and diagnosing/migrating ungoverned Teams agents to a private-network posture). Creators directory unchanged in this Interview-only sweep.

- [Standardised on Microsoft: compose the enterprise agent platform on Foundry — GA core, preview shell, and where Agent 365 begins](0337-standardised-on-microsoft-compose-enterprise-agent-platform-foundry-ga-preview-agent-365.html)
- [Your team published agents to Teams with no governance and no private network: diagnose the exposure and migrate without downtime](0338-published-agents-to-teams-no-governance-no-private-network-diagnose-migrate.html)
<!-- microsoft-foundry-interview-bumped -->

## New — Agent frameworks: re-decide the pick, migrate off archived AutoGen (Dec 2026)

Agent-frameworks sweep (2026-12-31, seed Raju K): two practice-style questions (company —; re-deciding a ranking-driven framework pick by stack/problem/debug-maintain gates, and migrating production AutoGen/Semantic Kernel agents to Microsoft Agent Framework or an alternative). Creators directory unchanged in this sweep.

- [Your team picked CrewAI because a post ranked it first — re-decide the framework choice by stack, problem shape and debug/maintain surface](0339-team-picked-crewai-from-a-ranking-typescript-stateful-approval-workflow-re-decide-framework-by-stack.html)
- [Your team is still on archived AutoGen (and Semantic Kernel) in production — migrate to Microsoft Agent Framework or an alternative](0340-team-on-archived-autogen-semantic-kernel-migrate-to-microsoft-agent-framework-vs-alternatives.html)
<!-- agent-frameworks-interview-bumped -->

## New — LLM gateway: flat API traffic, doubled bill (Dec 2026)

LLM-gateway sweep (2026-12-31, seed Priyanka Todkar): one practice-style question (company —; diagnose 200-token requests becoming 8,000-token requests, design API + LLM gateway together, token vs request limits, budgets, routing/fallback, semantic-cache caveats, when to introduce/refuse, blurred product boundary). Creators directory unchanged in this Interview-only sweep.

- [API traffic is flat but the LLM bill doubled — diagnose 200-token requests becoming 8,000-token requests, and design the API gateway and LLM gateway together](0341-api-traffic-flat-llm-bill-doubled-200-vs-8000-tokens-api-llm-gateway.html)
<!-- llm-gateway-interview-bumped -->

## New — TinyLoRA claim diligence and LoRA variant selection (Dec 2026)

TinyLoRA sweep (2026-12-31, seed Lan Chu): two practice-style questions (company —; diligencing a vendor 13-parameter adapter claim against the exact GRPO/SFT evidence, and choosing a LoRA variant under memory, activation and quality constraints with whole-model counts). LoRA/QLoRA basics stay in 0160.

- [Vendor claims a 13-parameter adapter matches LoRA fine-tuning — diligence the claim before you ship it (AI engineering)](0342-vendor-claims-13-parameter-adapter-matches-lora-fine-tuning-diligence-the-claim.html)
- [Choose a LoRA variant under memory, activation and quality constraints: LoRA vs QLoRA vs LoRA-FA vs VeRA vs DoRA vs TinyLoRA](0343-choose-lora-variant-under-memory-activation-quality-constraints-qlora-lora-fa-vera-dora-tinylora.html)
<!-- tinylora-interview-bumped -->

## New — FDE coding/decomposition/take-home questions (Dec 2026)

- [FDE coding screen: dedupe and rate-limit a customer event stream live — duplicates, ordering and tenant fairness](0344-fde-coding-screen-dedupe-and-rate-limit-a-customer-event-stream-live-duplicates.html)
- [Debug an unfamiliar codebase live: duplicate charges after webhook retries — reproduce, localise, minimal fix, regression proof](0345-debug-an-unfamiliar-codebase-live-duplicate-charges-after-webhook-retries-reprod.html)
- [Concurrency coding drill: build an effectively-once job processor — idempotency, per-key ordering, race tests](0346-concurrency-coding-drill-build-an-effectively-once-job-processor-idempotency-per.html)
- [FDE decomposition: a warehouse operator says stockouts are killing us — scope, prototype and prove value in two weeks](0347-fde-decomposition-a-warehouse-operator-says-stockouts-are-killing-us-scope-proto.html)
- [Take-home deep dive: defend your shipped FDE project — evals, cost, security, failures and what you would rebuild](0348-take-home-deep-dive-defend-your-shipped-fde-project-evals-cost-security-failures.html)
- [Learning on the spot: integrate an unfamiliar customer API in 90 minutes — docs, auth, pagination, errors, idempotent writes](0349-learning-on-the-spot-integrate-an-unfamiliar-customer-api-in-90-minutes-docs-aut.html)

Creators from this sweep are in the [creators directory](creators-directory.html).
<!-- fde-instagram-bumped -->

## New — RAG pattern selection under cost cap + long-document attention (Dec 2026)

RAG-patterns sweep (2026-12-31, seed Palanisamy Ramasamy, framing only): two practice-style questions (company —; compose Self/CRAG/Adaptive/Agentic/GraphRAG under a hard per-query cap with a refusal list, and diagnose buried-clause long-document retrieval — chunking, rerank weighting, ordering, compression).

- [Standard RAG keeps failing and finance capped cost per query: choose and compose Self-RAG, CRAG, Adaptive, Agentic or GraphRAG — and say what you refuse to add](0350-standard-rag-failing-cost-cap-choose-compose-self-crag-adaptive-agentic-graphrag-refuse.html)
- [Answers are buried in 300-page contracts: diagnose long-document retrieval and redesign chunking, rerank weighting, context ordering and compression](0351-answers-buried-300-page-contracts-long-document-chunking-rerank-ordering-compression.html)
<!-- rag-patterns-interview-bumped -->

## New — AI voice blind-test claim diligence (Jan 2027)

Practice-style, company —: evaluate 3/12 caught (chance-compatible, false positives missing), then design own-voice approve-before-publish pipeline you'd ship.

- [Founder claims AI posts fooled him 9/12 — evaluate, then design](0352-founder-ai-posts-fooled-9-of-12-blind-test-evaluate-claim-design-pipeline.html)
<!-- ai-voice-blind-test-interview-bumped -->
