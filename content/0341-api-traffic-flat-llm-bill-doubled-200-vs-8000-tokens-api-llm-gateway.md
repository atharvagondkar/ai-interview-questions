---
title: 'API traffic is flat but the LLM bill doubled — diagnose 200-token requests becoming 8,000-token requests, and design the API gateway and LLM gateway together'
group: Latest — Dec 2026 update
order: 341
---

# API traffic is flat but the LLM bill doubled — diagnose 200-token requests becoming 8,000-token requests, and design the API gateway and LLM gateway together

> Category: System design / AI platform · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material, and not a reported interview question. Curated-topic provenance only: Priyanka Todkar's API-gateway-vs-LLM-gateway post (https://lnkd.in/p/dkjQfpkG), whose flat-traffic/doubled-bill hook is the trigger; no seed wording, diagrams or claims are reused, and author claims are unverified. Product facts below were checked against vendor documentation on 2026-12-31 (see Sources) — re-verify tier/licence gating before relying on them. All scenario numbers and prices are labelled hypotheticals.

## Prompt

Your product already sits behind a mature API gateway: authentication, request rate limiting, routing, load balancing and dashboards all look healthy, and the request graph is flat month over month. The LLM bill has doubled. A first look suggests the mix changed underneath the flat graph: requests that used to cost about 200 tokens now cost about 8,000 tokens. Leadership asks three things. One: diagnose where the tokens — and therefore the money — actually went; do not guess. Two: design the control plane you would put in place, placing an LLM gateway (if it earns its hop) relative to the existing API gateway, and say what each layer owns and must never be asked to do. Three: defend the controls — token limits versus request limits, dollar budgets, model routing and fallback, semantic caching — including when you would refuse to introduce an LLM gateway at all. Note that the product boundary has blurred: some API gateways now ship token policies, and some LLM gateways lack features their category name implies. Your design must survive that fact.

## Angle

The scored core is the unit-of-control shift. An API gateway meters *requests*, which are roughly uniform; LLM traffic is metered in *tokens and dollars*, and one request can cost forty times another (200 vs 8,000 tokens) while looking identical on a request dashboard. Strong candidates first decompose the bill before designing anything, then place two layers that work together — API gateway at the edge for identity and request traffic, LLM gateway behind it for model traffic — and finally show judgement about when the second layer is not worth its hop, its failure mode, and its loss of provider-specific features. Candidates who recite two feature lists side by side, who claim "API gateways count requests, LLM gateways count tokens" as a 2026 product fact, or who promise semantic-cache savings without correctness caveats, fail the follow-ups.

## Definitions first

- **Unit of control.** Classic API-gateway policies (auth, quotas, spike arrest, load balancing) count requests and assume each is short-lived, similar in cost, and binary in outcome. LLM calls break every assumption: long streaming responses, cost variance of orders of magnitude, non-deterministic output, and a 200 status that does not mean the meter stopped — tokens keep billing until the stream ends, and a client disconnect may or may not stop generation depending on the provider.
- **Token limit vs dollar budget — different controls.** A tokens-per-minute (TPM) limit or token quota bounds *rate and volume*; it does not cap dollars across differently priced models. A dollar budget bounds *spend*; it does not by itself protect a provider TPM quota or latency. Mature designs carry both, scoped per virtual key / team / tenant / feature, because each answers a different failure.
- **Token enforcement is approximate.** Output tokens are unknown before the call, so gateways estimate prompt tokens, reserve against a worst case (input + `max_tokens`), then reconcile with provider-reported usage after the response. Under concurrency, documented behaviour in several products is temporary overshoot. Anyone teaching token limits as hard pre-flight ceilings is wrong; the design question is how much overshoot you tolerate and how you settle it (see [budget enforcement under concurrency](0238-design-budget-enforcement-that-fails-closed-under-concurrency.html)).
- **Semantic cache ≠ exact cache.** Exact cache returns a stored response for an identical request. Semantic cache embeds the prompt and returns a stored response for a *similar* prompt above a similarity threshold — which can return a wrong, stale, or another tenant's answer if threshold, partitioning and invalidation are careless. Several products marketed as LLM gateways document exact-match caching only; the label guarantees nothing.
- **Fallback ≠ load balancing.** Load balancing spreads traffic across equivalent backends. LLM fallback crosses providers/models with different APIs, prices, context limits, safety behaviour and quality. A fallback that silently downgrades quality, drops tool-calling, or changes data-residency is a product decision, not an infrastructure reflex.
- **The boundary has blurred (verified 2026-12-31).** Kong, Azure API Management and Google Apigee document token-denominated limits, semantic caching and prompt/response guardrails *inside* the API-management product; classic AWS API Gateway usage plans still throttle by requests (AWS itself warns not to rely on them to control costs), with token limiting living in Bedrock / Bedrock AgentCore Gateway instead. Microsoft now sells a dedicated Azure AI Gateway distinct from AI capabilities inside API Management. Cloudflare AI Gateway and Helicone document identical-request caching, not semantic caching. So the interview-correct statement is about *layers and policies*, not product categories: which layer owns token/cost governance, wherever it physically runs.

$$ \text{bill} = \sum_{\text{requests}} \left( t_{\text{in}} \cdot p_{\text{in}} + t_{\text{out}} \cdot p_{\text{out}} \right) \qquad \text{requests flat} \;\not\Rightarrow\; \text{bill flat} $$

$$ \bar{t} = (1-q)\cdot 200 + q\cdot 8000 = 200 + 7800q \qquad q: 5\% \to 12.6\% \;\Rightarrow\; \bar{t}: 590 \to 1180 \;\text{(bill doubles, requests flat)} $$

$$ \text{reserve} = \hat{t}_{\text{in}} \cdot p_{\text{in}} + t_{\text{max\_out}} \cdot p_{\text{out}} \qquad \text{settle} = \text{reserve} - \text{provider-reported actual} $$

## Model solution — key points

1. **Diagnose before designing: decompose the bill.** Split spend by feature, tenant/team, model, input vs output tokens, cached vs uncached input, retries, and success vs failed/abandoned streams; plot tokens-per-request percentiles (p50/p90/p99), not just the mean, because a small share of 8,000-token requests moves the bill while the median barely moves (the mix equation above). Then attribute the delta: longer context (RAG chunk count/size creep, conversation history resent every turn, tool schemas bloating the prompt), reasoning/thinking tokens switched on by a model upgrade, output length (`max_tokens` raised, stop sequences lost), retries and agent loops multiplying calls per user action, a routing change sending traffic to a pricier model, prompt-cache hit-rate collapse (see [prompt caching enabled but the bill did not move](0237-prompt-caching-enabled-but-bill-did-not-move-debug-it.html)), or genuine product growth in a heavy feature. The deliverable is a ranked attribution — "x% of the increase is feature A's context growth" — not a vibe. Cost per *successful task*, not cost per request, is the product metric; a doubled bill with doubled task success is a different conversation from a doubled bill at flat success (compare [the $20K-to-$250K bill](0158-llm-bill-went-from-20k-to-250k-a-month-while-quality-stayed-flat.html)).
2. **Place the layers together; neither replaces the other.** Edge/API gateway: TLS, WAF, client auth, API products/subscriptions, request quotas, generic routing to services. LLM gateway behind it, on model traffic only: virtual keys per team/feature (real provider keys never leave the gateway), token/cost governance, model aliases and routing, fallback chains, exact/semantic cache, prompt/response/tool guardrails, and token/cost observability per request and task. If tools/agents are in scope, an MCP gateway is a third layer governing tool access — services vs models vs tools — not a reason to overload either of the first two. State what each layer must never do: the API gateway must not be asked to infer token cost from request counts; the LLM gateway must not become the public edge (no WAF/client-auth duplication) or a general service mesh.
3. **Limits: requests AND tokens AND dollars, each scoped.** Keep request limits at the edge for abuse and fairness. Add TPM/token-quota limits per virtual key/team/tenant at the LLM layer to protect provider quotas and stop one tenant's 8,000-token requests starving everyone — with estimate-reserve-reconcile accounting and a stated overshoot tolerance. Add dollar budgets with soft alerts (e.g. 75/90/95%) and a pre-decided hard behaviour: degrade to a cheaper model, queue, or block with a clear error — chosen per feature with the product owner *before* the budget fires, because degrade-vs-block is a product decision (a support copilot degrading beats blocking; a regulated workflow may prefer blocking to a weaker model's answer). Alert on burn rate, not just month-end totals, so the next doubling is caught in a day.
4. **Routing and fallback as policy, not magic.** Route by task complexity/cost/latency with evals proving the cheaper model is good enough per slice — routing savings claims without quality measurement are marketing. Fallback chains need circuit breakers, timeouts that respect streaming (time-to-first-token vs total), idempotency awareness (a retried generation is a second bill, and possibly a second side effect if tools fired), and explicit rules for what may fall back where: data-residency, context-window fit, tool-calling and structured-output support, and safety behaviour must match or the fallback is refused. Test fallback by killing the primary in staging; an untested fallback is a hope. Record which model actually served each request, or cost/quality attribution is fiction.
5. **Semantic cache with caveats, or not at all.** It earns its place only for repeated, similar, low-risk questions (FAQ-style enterprise queries) with: a conservative similarity threshold tuned on labelled pairs, tenant/permission partitioning (never serve one tenant's answer to another), invalidation/TTL for changing facts, exclusion of personalised, time-sensitive, regulated and tool-side-effect traffic, and a measured false-hit rate with quality sampling. Microsoft's own guidance warns similarity can return incorrect, outdated or unsafe responses; LiteLLM warns semantic caching goes badly wrong on agentic traffic. Prefer exact cache and provider prompt caching first — deterministic wins before probabilistic ones. Any claimed hit-rate or savings number must come from your workload, not a vendor post.
6. **Guardrails and observability are placement decisions.** Specify where checks run — prompt, response, tool call — and what happens on streamed responses, where output checks may not run at all in some products (a documented gap, not a hypothetical). Log per request: virtual key, feature, model served, input/output/cached tokens, cost, TTFT and total latency, cache outcome, fallback taken, guardrail verdicts — with prompt/response logging governed by PII/redaction and retention policy, because the gateway sees everything and becomes the most sensitive log store you own. This telemetry is what makes step 1 possible next time; without it you are buying a proxy and keeping the blindness.
7. **When to introduce one — and when to refuse.** Introduce when a second provider, a second team, a budget owner, or a security review arrives; when token/cost variance is material; when keys, quotas and audit must be centralised (the enterprise-scale version is [design an enterprise AI gateway for 10k internal apps](0230-design-an-enterprise-ai-gateway-for-10k-internal-apps.html), and the promise-keeping version is [one AI gateway across three clouds](0232-regulated-customer-wants-one-ai-gateway-across-three-clouds-what-do-you-promise.html)). Refuse — for now — for a single model, single team, low volume, no budget owner: a thin internal wrapper with token/cost logging, a `max_tokens` cap and a spend alert gets most of the value without a new hop, a new single point of failure, added latency, or losing provider-specific features the abstraction hides. Build-vs-buy is then a real comparison (open-source proxy, API-gateway AI policies you already license, dedicated AI gateway, hyperscaler gateway), checking tier/licence gating per feature — several token/budget features are enterprise-tier or absent on consumption tiers — and vendor status, not just feature matrices.
8. **Roll out like a control plane, because it is one.** Shadow mode first (log and meter, enforce nothing) to validate attribution against the provider invoice; then alerts; then soft budgets; then enforcement per team with an escape hatch. The gateway itself needs HA, latency budget (its overhead measured, not claimed), failure behaviour decided in advance (fail open for availability or fail closed for spend/security — per feature, again), and config change control, because a routing-config typo is now an outage or a bill.

## Diagram

```text
Clients / internal apps
  |
  v
API gateway (edge): TLS, WAF, client auth, request quotas, service routing
  |  counts REQUESTS - cannot see token cost
  v
LLM gateway (model traffic): virtual keys, TPM + dollar budgets (reserve/reconcile)
  |  model aliases, routing, fallback + circuit breakers
  |  exact cache -> prompt cache -> semantic cache (partitioned, measured)
  |  guardrails (prompt / response / tool; streaming behaviour stated)
  |  telemetry: tokens, cost, model served, TTFT, cache/fallback outcome
  +--> Provider A (primary)   +--> Provider B (fallback, policy-checked)
  +--> Self-hosted / small model (cheap tier, eval-proven per slice)
MCP gateway (if agents): tool access, permissions, audit - third layer, separate job
Diagnosis loop: bill decomposed by feature/tenant/model/in-vs-out -> ranked attribution
```

## Worked example

Hypothetical (illustrative only; prices invented for arithmetic, not any provider's): 2M requests/month, flat. Mix shifts from 5% to 12.6% heavy requests, so mean tokens rise 590 → 1,180 and the token bill doubles with zero request growth — exactly the dashboard illusion in the prompt. Attribution (hypothetical) finds: 55% of the increase from one feature whose RAG context grew from 4 to 12 chunks, 25% from a model upgrade that enabled reasoning tokens by default, 12% from retry storms on timeouts, 8% genuine heavy-feature growth. Fixes in order: cap and re-tune retrieval (fewer, better chunks; measure answer quality, not just tokens), make reasoning effort an explicit per-feature setting, fix timeout/retry policy with idempotency keys, then put the LLM layer in shadow mode to verify metering against the invoice before enforcing per-team TPM and dollar budgets with degrade-to-cheaper-model for the copilot and block-with-error for the regulated workflow. Semantic cache is piloted only on the FAQ slice with tenant partitioning and a false-hit budget; if false hits exceed it, the pilot dies. All numbers hypothetical; the sequence — attribute, fix causes, meter in shadow, then enforce — is the reusable part.

## Alternates

- **Fold it into the existing API gateway's AI policies:** correct when you already license Kong/Azure APIM/Apigee and their token-limit, semantic-cache and guardrail policies cover your needs — one control plane, one vendor. Price the tier/licence gating and the feature gaps (token quota is not a dollar budget in some policies) before assuming parity.
- **Hyperscaler dedicated gateway (e.g. Bedrock AgentCore Gateway, Azure AI Gateway):** correct when the estate is committed to that cloud and its identity/policy integration matters more than provider neutrality; check what is not documented (e.g. semantic response cache, dollar budgets) rather than assuming category completeness.
- **Open-source proxy (e.g. LiteLLM) self-hosted:** correct when you need virtual keys, budgets and routing with data staying in your VPC and you accept operating it — HA, Redis-backed shared limits/cache, upgrades — as a product, not a sidecar.
- **No gateway, disciplined wrapper:** correct for single-provider/single-team/low-volume; token/cost logging, caps and alerts in a thin internal client, revisited when a trigger (second provider/team/budget owner/security review) fires.
- **Managed LLM gateway:** correct when speed matters and prompt data leaving your boundary is acceptable under your compliance posture; verify current ownership/status and plan gating of every feature you depend on — this market consolidates and rebrands quickly.

## Traps

- Reciting "API gateways count requests, LLM gateways count tokens" as a product fact in 2026 — Kong/APIM/Apigee ship token policies; classic AWS API Gateway does not. Teach layers and policies.
- Designing before diagnosing: no bill decomposition, no attribution, gateway bought to treat a context-bloat bug.
- Reporting mean tokens/request while the p99 mix shift drives the bill; flat requests mistaken for flat cost.
- Equating token quota with dollar budget, or either with provider-quota protection; each bounds a different failure.
- Calling token limits hard caps — output tokens are unknown upfront; reserve/reconcile and state overshoot tolerance.
- Semantic cache everywhere: no tenant partitioning, no false-hit measurement, personalised/regulated/agentic traffic included, vendor hit-rates quoted as your savings.
- Fallback as reflex: silent quality downgrade, residency/tool/structured-output mismatch, retries double-billing or double-firing side effects, fallback never tested.
- Guardrails as a checkbox: placement unspecified, streamed-output behaviour unknown, gateway logs full of unredacted prompts.
- Adding the gateway for one model and one team — new hop, new SPOF, provider features hidden, no budget owner to use the controls.
- Ignoring the gateway's own failure/latency/config risk, and enforcing budgets before shadow-mode metering reconciles with the invoice.

## Follow-ups

- **"Our API gateway already rate-limits. Why didn't it stop the bill?"** — Pointer: it counts requests; 200-token and 8,000-token requests are identical to it. Cost variance lives in tokens, so governance must meter tokens/dollars per key/team/feature.
- **"Token limit or dollar budget — pick one."** — Pointer: refuse the choice; TPM protects provider quota/fairness, dollars bound spend across differently priced models. If forced, dollars for finance, TPM for reliability — and name what you lose.
- **"Budget hits 100% mid-month. Block or degrade?"** — Pointer: pre-decided per feature with the product owner; degrade where a cheaper model is eval-proven, block where a wrong answer is worse than none; alerts at burn-rate thresholds so it is never a surprise.
- **"Semantic cache vendor promises 40% savings. Ship it?"** — Pointer: your workload or it did not happen; pilot on low-risk repeated queries, tenant-partitioned, false-hit rate measured, exact/prompt cache first, kill criteria stated.
- **"Primary provider is down; fallback model is weaker and in another region. Go?"** — Pointer: only if policy pre-approved that pairing for that feature — residency, context, tools, safety, quality floor; otherwise queue/block honestly rather than silently downgrading.
- **"When would you tell us not to build this?"** — Pointer: single provider/team, low volume, no budget owner, no security review — wrapper + logging + caps + alerts, revisit on triggers; the gateway must earn its hop.
- **"How do you know the gateway's numbers are true?"** — Pointer: shadow-mode reconciliation against provider invoices and usage APIs, per-request model-served logging, overshoot measured under concurrency before enforcement.

## Rubric (/100)

- Diagnosis: bill decomposed (feature/tenant/model/in-vs-out/retries/cache), percentile mix shift, ranked attribution, cost per successful task: 25
- Layer design: API vs LLM (vs MCP) placement, ownership boundaries, virtual keys, what each layer must never do: 20
- Controls: request + token + dollar limits scoped per key/team, reserve/reconcile honesty, degrade-vs-block decided per feature: 20
- Routing/fallback and cache judgement: eval-proven routing, policy-checked fallback, semantic-cache caveats and measurement: 15
- Blurred-boundary accuracy: per-product reality (token policies in API gateways, exact-only caches, tier gating, vendor status), no category slogans: 10
- When-not-to-build, rollout (shadow → alert → enforce), gateway's own HA/latency/failure behaviour: 10

## Closing

A flat request graph proves nothing about LLM cost, because requests are not the unit being billed. Decompose the bill until the tokens have owners, put token/dollar governance on model traffic behind the edge gateway — in whichever product actually implements it — and make the second gateway earn its hop against the honest alternative of a disciplined wrapper. That is the difference between reciting two feature lists and designing a control plane.

## Sources

- Seed trigger: Priyanka Todkar, https://lnkd.in/p/dkjQfpkG — flat-traffic/doubled-bill framing only; analysis is this question's. Author claims unverified; no seed wording reused.
- Primary (vendor docs, checked 2026-12-31): Kong AI Gateway and AI Rate Limiting Advanced https://developer.konghq.com/ai-gateway/ · https://developer.konghq.com/plugins/ai-rate-limiting-advanced/ · AWS API Gateway usage plans https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-usage-plans.html · Bedrock AgentCore Gateway inference targets and rate limits https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-targets-inference.html · https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-rate-limits-metrics.html
- Primary: Azure AI Gateway vs API Management https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service · APIM token-limit and semantic-cache policies https://learn.microsoft.com/en-us/azure/api-management/llm-token-limit-policy · https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy · Google Apigee AI token policies https://cloud.google.com/apigee/docs/api-platform/tutorials/using-ai-token-policies
- Primary: Cloudflare AI Gateway features/changelog https://developers.cloudflare.com/ai-gateway/features/ · LiteLLM proxy architecture, budgets, caching https://docs.litellm.ai/docs/proxy/architecture · https://docs.litellm.ai/docs/proxy/budgets · https://docs.litellm.ai/docs/proxy/caching · Helicone gateway/caching https://docs.helicone.ai/gateway/overview · https://docs.helicone.ai/features/advanced-usage/caching
- Cross-links in this site: [enterprise AI gateway for 10k internal apps](0230-design-an-enterprise-ai-gateway-for-10k-internal-apps.html), [one AI gateway across three clouds](0232-regulated-customer-wants-one-ai-gateway-across-three-clouds-what-do-you-promise.html), [budget enforcement under concurrency](0238-design-budget-enforcement-that-fails-closed-under-concurrency.html), [prompt caching enabled but bill did not move](0237-prompt-caching-enabled-but-bill-did-not-move-debug-it.html), [LLM bill $20K to $250K](0158-llm-bill-went-from-20k-to-250k-a-month-while-quality-stayed-flat.html), [rate limiter design](0051-rate-limiter-design.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-engineering-syllabus/ · https://atharvagondkar.github.io/ai-pm-syllabus/ · https://atharvagondkar.github.io/system-design-syllabus/
