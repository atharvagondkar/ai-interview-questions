---
title: 'MCP App versus text tool result: interactive UI in chat — sandboxing, host trust, state sync and fallback'
group: AI Engineering
order: 279
---
# MCP App versus text tool result: interactive UI in chat — sandboxing, host trust, state sync and fallback

> Category: MCP Apps / UI surfaces · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified; beta/stable/GA status and roadmap caveats are stated in the solution.

## Prompt

Your MCP server can return a rich interactive App (stable extension: server-shipped HTML rendered in a sandboxed iframe in supporting hosts, UI templates declared ahead of time) or a plain text/structured tool result. A teammate wants Apps everywhere because demos look great. Decide where Apps earn their complexity and where text wins, and design the security and UX contract: sandboxing and CSP, what the iframe may ask the host to do, how UI state syncs with server truth, versioning and review of shipped bundles, accessibility, and the fallback when the host does not support Apps.

## Angle

an App is untrusted code asking for user-authorised actions: the bridge is an API to defend, and text remains the universal fallback

## Model solution — key points

- Decision rule: Apps earn complexity when the task is inherently spatial or iterative — charts to explore, forms with validation, maps, diffs, multi-step selection — where text forces error-prone round-trips. Text/structured results win for answers the model must reason over, copy-paste artefacts, accessibility-critical flows, and anywhere host support is uncertain. The model also needs a text summary of what the App shows, or the conversation loses the thread.
- Status precision: Apps (SEP-1865) is the stable first official extension; servers declare UI templates (ui:// resources) ahead of time and hosts render them in a sandboxed iframe. Stable protocol does not mean universal host support — capability-check and fall back.
- Sandbox and CSP contract: minimal sandbox attributes, CSP locked to declared origins, no host credentials or tokens inside the frame, no ambient access to the conversation. The bundle is treated as untrusted code even when it comes from a first-party server, because servers get compromised and bundles get supply-chained.
- Bridge as defended API: every message from iframe to host is validated against a schema; every tool call the UI requests is authorised as the user with the same policy as model-initiated calls, rate-limited, and attributable in audit as UI-initiated. A pretty button must not become a privilege-escalation path around approval gates.
- State sync: server state is truth, UI state is a view. Rehydrate on reconnect, version the state schema, handle concurrent edits (user in the App, agent acting in chat) with explicit conflict rules, and never let stale UI act on stale state without revalidation before side effects.
- Versioning, review, kill switch: immutable content-addressed bundles, version pinned in the tool declaration, staged rollout, prefetch/security scanning, signing, and a per-version kill switch that degrades to text. Review the bundle like shipped code, because it is.
- UX and accessibility: keyboard navigation, screen-reader text equivalents, loading and error states inside the frame, and a visible provenance label so users know which server shipped the UI they are trusting with clicks.
- Metrics: render success by host, fallback rate, bridge error and authorisation-denial rates, task completion App versus text, and time-to-interactive. If text completes as well, delete the App.

## Diagram

```text
Server declares ui:// template, pinned bundle version
        |
        v
Host renders sandboxed iframe, CSP enforced
        |
        v
Bridge validates messages, authorises tool calls as user
        |
        v
Server state truth; text fallback for unsupported hosts
```

## Worked example

Hypothetical worked example (illustrative numbers only). A data-analysis server ships an App for exploring query results: chart, filters, drill-down. In supporting hosts, task completion rises from 61% (text tables pasted back and forth) to 84%, and median turns drop from 7 to 3. The bridge authorises 12,000 UI-initiated tool calls in the first month; policy denies 37 that tried to run write queries from a read-only session — exactly the escalation the defended bridge exists to stop. A bundle bug ships in v14: the kill switch degrades that version to text within minutes while v13 continues in other hosts. In non-supporting hosts (22% of sessions), the structured text fallback completes at the old 61% rate with no broken renders, because fallback was designed first, not bolted on.

## Alternates

- **Structured text with model-rendered tables/charts.** Wins for reasoning-heavy answers, maximum host compatibility and accessibility; loses for spatial exploration and validated multi-field input.
- **Link out to a full web app.** Wins for complex, long-lived workflows needing full browser capability; loses in-conversation context, attribution continuity and completion rate.

## Traps

- Apps everywhere for demo value, including answers the model needs as text to reason over.
- Trusting the iframe because the server is first-party; bundles are supply-chain surface.
- UI-initiated tool calls bypassing the approval policy that model-initiated calls obey.
- UI state treated as truth, so a stale frame acts on stale data.
- No text fallback, so unsupported hosts get a broken or empty result.

## Follow-ups

**1. How does the model stay aware of what the user did in the App?**
The App returns structured state summaries through the bridge into the conversation; the model reasons over the summary, not pixels. Design the summary schema as carefully as the UI.

**2. A server ships a malicious bundle update. Containment?**
Signing plus review/prefetch scanning, staged rollout, sandbox/CSP limits blast radius, bridge authorisation caps actions, kill switch degrades to text, audit attributes every UI-initiated call.

**3. Where do credentials live during App interactions?**
Never in the frame. Host or server holds them; UI requests actions, the authorised layer executes with user-scoped policy.

**4. How do you test across hosts with different Apps support?**
Capability matrix, contract tests for bridge messages, fallback snapshot tests, render-success telemetry sliced by host and bundle version.

**5. Accessibility requirements?**
Keyboard-first interaction, screen-reader equivalents for every visual state, text summary parity; an App that excludes users is a regression, not a feature.

**6. When do you kill an App and go back to text?**
When completion, turns-to-complete or error rates do not beat text, or bridge denial/error rates show the surface is being abused or misunderstood.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Decision rule: App vs text vs link-out | 20 |
| Sandbox, CSP, bundle supply chain | 25 |
| Bridge authorisation + attribution | 25 |
| State sync, versioning, kill switch, fallback | 20 |
| Accessibility + metrics | 10 |

## Closing

An MCP App is untrusted code, shipped by a server, asking a host to perform user-authorised actions — design it that way and it becomes a genuine product surface instead of a demo trick. Apps earn their place for spatial, iterative work where text round-trips fail; text remains the reasoning substrate, the accessibility baseline and the universal fallback. Sandbox and CSP contain the bundle, the bridge authorises every UI-initiated call under the same policy as model-initiated ones, server state stays truth while UI state is a rehydratable view, and immutable versioned bundles with a kill switch make bad ships reversible. Measure completion against text, and keep only the Apps that win. Review bridge denials and fallback rates by host every release, rehearse the kill switch before you need it, and remember that every pixel inside the frame is asking for trust the text result never needed.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Sydney Runkle, LinkedIn post 2026-12-28 (seed: Apps for multi-surface agents), verified against MCP Apps status (stable, SEP-1865, sandboxed iframe) in the sweep dossier. No company attribution; author claims unverified; multi-surface mapping is author framing.
- Source: https://lnkd.in/p/dFbmWssC
