---
title: 'Your team picked CrewAI (or Mastra / Pydantic AI) because a post ranked it first — your stack is TypeScript, your problem is a stateful approval workflow, and nobody can debug the trajectory at 3 a.m. Re-decide the framework choice by stack, problem shape and debug/maintain surface, and defend what you keep, swap or refuse'
group: Latest — Dec 2026 update
order: 339
---

# Your team picked CrewAI (or Mastra / Pydantic AI) because a post ranked it first — your stack is TypeScript, your problem is a stateful approval workflow, and nobody can debug the trajectory at 3 a.m. Re-decide the framework choice by stack, problem shape and debug/maintain surface, and defend what you keep, swap or refuse

> Category: AI Engineering / agent framework selection · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Raju K's agent-frameworks post (2026-12-30, https://lnkd.in/p/dwJdigwS), whose stack/problem/debug-maintain framing is directionally right but whose flat 15-framework list mixes categories and omits LangGraph; corrections below are this question's. Framework facts (languages, lock-in, licences, maintenance status) come from primary docs/repos checked 2026-12-31 — re-verify fast-moving versions before relying on them. Scenario numbers are labelled hypotheticals.

## Prompt

Three months ago your team adopted an agent framework because a widely shared post ranked it first. The pick was CrewAI — the same failure occurs in variants of this scenario with Mastra or Pydantic AI chosen the same way. Your production stack is TypeScript. Your actual problem is a stateful approval workflow: an agent prepares a consequential action (say, a refund, a contract change or an access grant), a human must approve it before it executes, approvals can take hours, the workflow must survive deploys, and every step must be auditable. It is now 3 a.m., an approval executed twice, and nobody on call can reconstruct the trajectory: what state the agent was in, which tool call fired, whether the retry or the original committed. Re-decide the framework choice from first principles — by stack, problem shape and debug/maintain surface — and defend what you keep, what you swap, and what you refuse to build on any framework. State your shortlist, the evidence you would gather before committing, the migration path off the current pick, and how you would prove the new choice is debuggable before the next 3 a.m.

## Angle

The scored core is refusing the ranking and re-running the decision as gates, not scores. The original pick failed three independent gates before features were ever relevant: **stack** (CrewAI and Pydantic AI are Python-only; the team is TypeScript), **problem shape** (role-based multi-agent metaphors and typed-output libraries do not own durable state, checkpointing or human-approval interrupts), and **debug surface** (nobody can reconstruct the trajectory, which is the operational definition of the wrong abstraction for a consequential workflow). Candidates who answer with a different favourite framework fail; candidates who sort the landscape into layers, eliminate by gate, shortlist at most two survivors plus the no-framework baseline, and specify a debuggability proof (pause/resume, replay from checkpoint, trajectory inspection under a simulated 3 a.m.) pass. The Mastra variant tests a subtler error: Mastra is TypeScript and legitimate, but choosing it from a ranking without checking durable-workflow semantics, the `ee/` enterprise-licence carve-out, or whether the team can debug it is the same process failure with a luckier outcome.

## Definitions first

- **Category before comparison.** The landscape is layers, not substitutes: provider harness SDKs (OpenAI Agents SDK, Claude Agent SDK), cloud frameworks (Google ADK, Microsoft Agent Framework, AWS Strands), graph/state runtimes (LangGraph — the incumbent for durable, approval-gated workflows, and the name ranking posts most often omit), TypeScript substrate vs framework (Vercel AI SDK streaming/UI toolkit; Mastra, the batteries-included agent framework built on it), typed/role-based Python (Pydantic AI, CrewAI, Agno), RAG pipelines (LlamaIndex, Haystack), a program optimiser (DSPy), a memory-first platform (Letta), a minimal code-agent library (Smolagents), and the no-framework/direct-API baseline. Comparing across layers is a category error; the decision starts by naming which layer the problem occupies. Here: durable orchestration with human approval, plus a streaming UI surface, plus retrieval as a sub-problem.
- **Gates multiply, scores add.** Fit is layer match × stack match × risk match × debug surface. A zero anywhere — wrong language, no checkpoint/interrupt semantics for an hours-long approval, no trajectory visibility — makes fit zero no matter how strong the evals, community or demo. Rankings implicitly add scores across categories; that arithmetic is how a Python-only role-metaphor framework gets adopted by a TypeScript team for an approval workflow.
- **Approval timing is a risk variable, not a feature.** Where the human gate sits (before the consequential tool call, not after), how long the pause can last, what state survives a deploy during the pause, and what happens on resume (replay side effects or continue from checkpoint) decide the runtime requirements: explicit state, durable checkpointing, interrupt/resume semantics, idempotent tool execution. A framework that cannot demonstrate pause-for-hours → deploy → resume → execute-exactly-once does not meet the problem shape, whatever its agent metaphor.
- **Lock-in, stated precisely.** Claude Agent SDK is the only hard single-model lock (Claude only, split licence, closed bundled binary). OpenAI Agents SDK is OpenAI-first, not OpenAI-only (compatible endpoints/adapters, feature gaps off the Responses API, tracing exports by default). Google ADK, Microsoft Agent Framework and Strands are model-agnostic with cloud-first defaults — the commitment is identity/deployment, not the model. Mastra's core is Apache-2.0 with `ee/` parts under an enterprise licence; Vercel AI SDK plain model strings route via Vercel AI Gateway unless direct provider packages are used. "Locked in" without naming which lock is not an engineering statement.
- **Legacy honesty.** AutoGen was archived in Nov 2026 with no security fixes and must not be recommended for new builds; Semantic Kernel is maintenance-only; both succeeded by Microsoft Agent Framework (1.0 GA Apr 2026). LlamaIndex.TS is deprecated/archived, Letta's V1 Python server retired, Swarm/Phidata/MemGPT are predecessor names. A shortlist containing any of these as a live option signals copy-forward research.

$$ \text{fit} = \text{layer} \times \text{stack} \times \text{risk} \times \text{debug} \qquad \text{any factor} = 0 \Rightarrow \text{reject, do not rank} $$

$$ \text{approval safety} = \text{pause durability} \times \text{resume correctness} \times \text{exactly-once side effects} \times \text{audit trail} $$

## Model solution — key points

1. **Diagnose the original decision before replacing it.** The failure was process, not taste: a flat ranking was treated as a recommendation across categories. CrewAI (Python-only, role/goal/backstory Crews plus deterministic Flows, telemetry on by default) fails the stack gate outright for a TypeScript team and the problem-shape gate for durable approvals; Pydantic AI (Python-only, typed deps/tools/outputs) fails stack and does not own approval durability either — it solves typed drift, a different problem; Mastra passes stack but was never checked against approval semantics, licence carve-outs or debug surface. Say this plainly, without blaming the post: the team's job was gates, and nobody ran them. Also separate the 3 a.m. incident from the framework verdict: the double execution is an idempotency/checkpointing failure that must be fixed in the tool layer regardless of framework — deterministic caps, idempotency keys and audit logs live outside the model and outside the framework.
2. **Name the layer and the requirements.** Durable orchestration: explicit state machine, checkpointing that survives deploys, interrupt/resume for human approval measured in hours, exactly-once side effects, full trajectory audit. Adjacent layers, decided separately: streaming UI for the approver/operator surface; retrieval over policy documents feeding the workflow; evals/observability over trajectories. Writing requirements per layer prevents the next category error — for example, choosing a RAG framework (LlamaIndex/Haystack) as if it owned approvals, or DSPy (an optimiser) as if it orchestrated.
3. **Run the gates over the whole landscape, out loud.** Stack (TypeScript) eliminates CrewAI, Pydantic AI, Agno, Haystack, Smolagents and LlamaIndex (Python-only; LlamaIndex.TS archived). Layer/risk (durable approval state) eliminates or demotes pure harness SDKs as the workflow owner — OpenAI/Claude SDKs can run an agent step, but the hours-long pause, checkpoint and resume semantics must come from somewhere, and if that somewhere is hand-rolled you have chosen the no-framework baseline and should say so. Survivors for the workflow layer: **LangGraph.js** (graph/state runtime, checkpointing, `interrupt()` human-in-the-loop, Python+TypeScript, MIT core with commercial/Elastic-licensed server pieces to check) and **Mastra workflows** (TypeScript-native, batteries included — agents, workflows, memory, RAG, evals, Studio — built on Vercel AI SDK; verify needed features are not under the `ee/` enterprise licence). Vercel AI SDK survives for the streaming UI layer, not as the durability owner. That is the shortlist: two, plus the explicit baseline of owning the loop/state yourself (see [fundamentals over frameworks](0292-fundamentals-over-frameworks-implement-the-agent-loop-tool-dispatch-and-stop-conditions-fr.html) and [12-factor ownership](0250-design-a-production-agent-the-12-factor-way-what-do-you-own-what-does-the-framework-own.html)).
4. **Decide on debuggability evidence, not feature lists.** Build the same approval slice in both finalists — prepare action → pause for approval → deploy during pause → approve → execute exactly once → full audit — and run the 3 a.m. drill on each: given only the on-call engineer's access, reconstruct state at the interrupt, identify which tool call committed, replay from checkpoint without re-firing side effects, and explain a simulated double-execution. Time it. The winner is the one the team can debug under pressure, which is the seed post's one durable rule — necessary, after the gates, as the tiebreaker; not sufficient as the whole decision. Include licence/telemetry/version checks in the same pass: Mastra `ee/` scope, LangGraph server terms, tracing export destinations, pinned versions (much of this landscape is 0.x or fast-moving), and exit cost with prompts/tool contracts/evals kept framework-neutral.
5. **Defend keep / swap / refuse explicitly.** *Keep:* the portable artefacts — prompts, tool contracts with idempotency and caps, evals, audit schema — and any layer that passed its gate (for example a Vercel AI SDK streaming surface, or Mastra if it wins the drill on evidence rather than ranking). *Swap:* the workflow owner, from the ranking pick to the drill winner, behind the existing tool contracts so the migration is glue, not product. *Refuse:* building approval durability, exactly-once execution or audit on framework folklore — those are deterministic engineering you own and test directly; refuse also any archived/maintenance option (AutoGen, Semantic Kernel for new work, LlamaIndex.TS) and any option whose trajectory the team cannot inspect.
6. **Migration path without a big bang.** Freeze new features on the current pick; put the consequential tool calls behind idempotency keys and deterministic caps immediately (this fixes the incident class before the migration lands); dual-run the approval slice on the new runtime in shadow with trajectory comparison; cut over by workflow type, not by date; keep rollback as re-pointing to the old path until the new one has survived a real approval cycle and a game-day 3 a.m. drill. Write the exit memo for the new pick at adoption time: portable artefacts, rewrite surface, what would trigger leaving.
7. **Prove it before the next incident.** Acceptance criteria stated in advance: pause-for-hours across a deploy resumes correctly; duplicate approval/execution attempts commit exactly once; on-call reconstructs a trajectory within a stated time budget using only production tooling; evals cover approval-slice trajectories, not just final answers; licence/telemetry/version posture documented. If a finalist cannot meet these in the prototype, it does not get adopted on roadmap promises.

## Diagram

```text
Ranking post -> flat list -> pick (category error: layers treated as rivals)
  |
  v
Re-decide as gates (multiply, any zero rejects):
  Layer?  durable approval orchestration (+ streaming UI, + retrieval)
  Stack?  TypeScript -> CrewAI / Pydantic AI / Agno / Haystack = OUT
  Risk?   pause hours, survive deploy, resume, execute exactly once
  Debug?  3 a.m. trajectory reconstruction drill on the finalists
  |
  v
Shortlist: LangGraph.js  vs  Mastra workflows  (+ no-framework baseline)
           Vercel AI SDK for streaming UI layer only
  |
  v
Keep prompts/tools/evals/audit -> swap workflow owner behind contracts
Refuse: archived AutoGen, maintenance Semantic Kernel, LlamaIndex.TS,
        approval durability built on folklore
```

## Worked example

Hypothetical (illustrative only): the approval workflow handles refunds above a cap; approvals median 40 minutes, p95 six hours; the double-execution incident cost one duplicate refund and an audit finding. Week one: idempotency keys on the refund tool, deterministic cap enforcement in the payment service, and an append-only audit log land on the current stack — incident class closed before any framework decision. Week two: the same slice is built in LangGraph.js and Mastra; both pause/resume correctly in the happy path, but in the drill the on-call engineer reconstructs the LangGraph checkpoint state and the committing tool call in minutes, while the Mastra trajectory requires vendor-platform access the team has not licensed (an `ee/`-adjacent observability path) — a licence/debug-surface finding, not a feature finding. Decision: LangGraph.js owns the approval workflow, Vercel AI SDK keeps the streaming operator UI, retrieval stays a separate layer feeding policy context, prompts/tools/evals remain framework-neutral. Shadow dual-run for two weeks, cut over by refund type, rollback by re-pointing, exit memo filed. All numbers hypothetical; the sequence — fix side effects first, gate, drill, then migrate — is the reusable part.

## Alternates

- **Mastra wins the drill:** entirely legitimate if the team debugs it faster, needed features are outside `ee/` or the enterprise licence is budgeted, and approval pause/resume/exactly-once are demonstrated, not asserted. The defence is evidence, and Vercel AI SDK remains its substrate, not a rival to eliminate.
- **Provider SDK plus owned durability:** OpenAI Agents SDK (TypeScript) or Claude Agent SDK (TypeScript, Claude-only lock accepted explicitly) runs the agent step while a durable workflow engine or your own checkpointed state machine owns pause/resume. Defensible when the harness semantics are the value and the team honestly owns the durability layer — that is the no-framework baseline wearing a harness, and should be named as such.
- **Google ADK (TypeScript) or Strands (TypeScript):** legitimate if the cloud commitment (Google Cloud / AWS identity, deployment, observability) is already made; model-agnostic, so argue cloud fit, not model lock. Microsoft Agent Framework enters only if the estate is .NET/Python — for this TypeScript team it fails the stack gate, and AutoGen/Semantic Kernel are not alternatives at all (archived/maintenance).
- **Refuse all frameworks for the workflow layer:** a small explicit state machine with checkpointed state, idempotent tools and trajectory logging, owned end to end. Correct when the workflow graph is small and stable; the burden is proving evals/observability parity, not apologising for simplicity.

## Traps

- Answering with a new favourite ("just use X") instead of gates, shortlist and a debuggability drill — same process failure, new logo.
- Treating the flat list as substitutes: DSPy vs CrewAI, Vercel AI SDK vs Mastra (substrate vs framework), LlamaIndex vs LangGraph (retrieval vs orchestration).
- Forgetting LangGraph, the incumbent for exactly this problem shape, because the ranking omitted it.
- Stack blindness: recommending Python-only frameworks to a TypeScript team, or LlamaIndex.TS (archived) for a TS retrieval layer.
- Lock-in shorthand: claiming ADK/Microsoft/Strands lock you to a model (they do not), or missing that Claude is a hard lock and OpenAI tracing exports by default.
- Licence blindness: Mastra `ee/` enterprise terms, Claude split licence/closed binary, LangGraph server terms, open-core platform paywalls discovered after adoption.
- Recommending archived/maintenance software (AutoGen, Semantic Kernel for new builds) or predecessor names (Swarm, Phidata, MemGPT, Letta V1) as live options.
- Putting approval, caps or exactly-once semantics in prompts or framework folklore instead of deterministic tool-layer enforcement.
- Migrating before fixing idempotency/audit — the incident class survives the framework swap.
- Debug/maintain as the only criterion: it is the tiebreaker after layer/stack/risk gates, not a substitute for them.

## Follow-ups

- **"Why not keep CrewAI and hire Python?"** Stack is a team constraint, not a preference: the on-call surface, hiring pool and surrounding services are TypeScript. Changing the team's language to fit a ranking pick inverts the decision; if leadership wants that, price it as an org change, not a framework choice.
- **"Mastra was ranked first too — was picking it wrong?"** The process was wrong even if the outcome survives: Mastra must still pass approval-durability, `ee/` licence and 3 a.m. debug gates on evidence. A lucky pick is not a decision method.
- **"How long can the approval pause be?"** As long as checkpoint durability, state expiry policy and business SLA allow — state the bound, test resume after deploy at that bound, and define expiry/escalation behaviour. "Indefinitely" is not an answer.
- **"What if approvals are usually instant?"** Then durability requirements relax and a lighter harness may win — re-run the risk gate with the real distribution, including the tail, because the tail is where double-execution lives.
- **"Where do evals fit?"** Trajectory evals on the approval slice (correct pause, correct tool, exactly-once, audit completeness), not only final-answer quality; the drill and the eval suite are the same artefacts viewed at 3 a.m. and in CI.
- **"How do you exit the new pick later?"** Portable prompts/tool contracts/evals, exportable state, documented rewrite surface, exit memo written at adoption. Exit cost is a selection input, not a surprise.

## Rubric (/100)

- Category/layer diagnosis of the original failure, incl. ranking-as-recommendation error: 20
- Gates run correctly (stack eliminations, problem-shape/risk requirements, approval timing): 25
- Shortlist quality (LangGraph.js / Mastra / baseline, Vercel AI SDK in its layer, LangGraph not omitted): 15
- Debuggability proof (pause/deploy/resume/exactly-once drill, trajectory reconstruction): 15
- Keep/swap/refuse defence, licence/telemetry/lock-in precision, archived options refused: 10
- Migration sequencing (idempotency first, shadow dual-run, rollback, exit memo): 10
- Honesty (practice-style framing, hypotheticals labelled, no invented benchmarks): 5

## Closing

The ranking was never the decision. Layer, stack, risk and debug surface — multiplied, not averaged — turn fifteen names into a shortlist of two and a drill that picks between them. That is the answer that survives the next 3 a.m.

## Sources

- Seed trigger: Raju K, 2026-12-30, https://lnkd.in/p/dwJdigwS — stack/problem/debug-maintain framing only; category and lock-in corrections are this question's. Author claims unverified.
- Primary: OpenAI Agents SDK https://developers.openai.com/api/docs/guides/agents/quickstart · Claude Agent SDK https://github.com/anthropics/claude-agent-sdk-python · Google ADK https://github.com/google/adk-python
- Primary: Microsoft Agent Framework https://github.com/microsoft/agent-framework · AWS Strands https://github.com/strands-agents/harness-sdk · LangChain overview https://docs.langchain.com/oss/python/langchain/overview
- Primary: Vercel AI SDK https://github.com/vercel/ai · Mastra https://github.com/mastra-ai/mastra · CrewAI https://github.com/crewaiinc/crewai · Pydantic AI https://pydantic.dev/docs/ai/models/overview/
- Primary: LlamaIndex https://github.com/run-llama/llama_index/ · Haystack https://github.com/deepset-ai/haystack · DSPy https://github.com/stanfordnlp/dspy · Letta Code https://github.com/letta-ai/letta-code · Smolagents https://github.com/huggingface/smolagents
- Cross-links in this site: [fundamentals over frameworks](0292-fundamentals-over-frameworks-implement-the-agent-loop-tool-dispatch-and-stop-conditions-fr.html), [12-factor ownership](0250-design-a-production-agent-the-12-factor-way-what-do-you-own-what-does-the-framework-own.html), [LangChain vs LangGraph scenario](0316-your-team-says-we-use-langchain-not-langgraph-because-we-don-t-need-hitl-or-checkpointing-yet-what-s-wrong-wit.html), [human approval resume](0215-human-approval-in-langgraph-what-breaks-on-resume.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-engineering-syllabus/ · https://atharvagondkar.github.io/ai-pm-syllabus/ · https://atharvagondkar.github.io/system-design-syllabus/
