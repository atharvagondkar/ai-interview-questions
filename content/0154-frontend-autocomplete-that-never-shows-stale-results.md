---
title: Frontend autocomplete that never shows stale results
group: System Design
order: 154
---
# Frontend autocomplete that never shows stale results

> Category: Frontend system design · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design an autocomplete search like Google that serves millions of users (frontend system design): suggestions while typing, fast response, keyboard navigation, empty/error states, mobile and accessibility — including preventing an older response from overwriting newer results.

## Angle

Frontend angle absent from existing bank/syllabus backend typeahead.

## Model solution — key points

- Diagram: Input component -> debounce (200–300ms) -> query cache (client) -> abortable fetch (AbortController + request sequence ID) -> API gateway -> suggestion service (Trie/prefix index, ranked) -> response rendered only if sequence is latest; combobox/listbox ARIA wiring.
- Race control is the core: cancel in-flight request and/or ignore responses whose query/sequence is not current — 'rea' must never overwrite 'react'.
- Debounce + minimum characters + client cache of prefix results; reuse narrower results to filter locally when safe.
- State minimal: query, suggestions, highlighted index, loading/error; keyboard up/down/enter/esc, ARIA combobox semantics, touch targets.
- Backend contract: p95 latency budget, ranked suggestions with personalisation/freshness trade-off, graceful empty/error UI without layout shift.
- Scaling: Millions of users x keystrokes: debounce+cache cuts requests ~5–10x; suggestion service is read-heavy prefix lookup, CDN/cache popular prefixes, shard index by prefix; protect with per-client rate limits.
- AWS/GCP/Azure: AWS: CloudFront + API Gateway + ECS/Lambda + ElastiCache/OpenSearch. GCP: Cloud CDN + Cloud Run + Memorystore/Elasticsearch on GKE. Azure: Front Door + Container Apps + Azure Cache/AI Search. Frontend hosted static on any CDN.

## Worked example

Typing 'react' = 5 keystrokes; debounce 250ms + cache typically yields 1–2 API calls instead of 5, and sequence guard makes the last call the only one that can render.

## Alternates — when each wins

- **Fully client-side Trie** — Small static corpus (e.g. country list); zero latency, bundle-size cost.
- **Server-driven UI suggestions** — When ranking/experiments change frequently; more payload, less client logic.

## Common traps

- Firing API per keystroke with no cancellation — stale overwrite bug in the prompt.
- No keyboard/ARIA — fails accessibility requirement explicitly asked.
- Spinner flicker/layout shift on every keystroke.
- Caching personalised suggestions across users/devices incorrectly.

## Follow-ups

- **Offline/slow network?** — Show cached suggestions, stale indicator, retry with backoff, never block typing.
- **Personalised vs popular ranking?** — Blend signals server-side, privacy consent, cache key includes segment not identity where possible.
- **Huge suggestion corpus updates?** — Index rebuild/swap async, versioned responses.
- **Mobile keyboard/viewport?** — Keep list above keyboard, scroll highlighted into view, large tap targets.
- **Analytics on selections?** — Log query+suggestion+position async, debounced, privacy-reviewed.
- **SSR/initial state?** — Hydrate without duplicate fetch; autocomplete is client-interactive by nature.

## Closing (60–90 seconds)

The winning answer is race-proofing: debounce, cancel, sequence-check, cache — then accessibility and a fast prefix backend.

## Source

Paraphrased from: Shivashankar (slug shivashankar08, LinkedIn post) — [source post](https://www.linkedin.com/posts/shivashankar08_frontendsystemdesign-systemdesign-frontenddeveloper-activity-7487484478743814145-cB_f)
