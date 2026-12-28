---
title: Custom package installer from multiple repos, multithreaded
group: Forward Deployed Engineering
order: 142
---
# Custom package installer from multiple repos, multithreaded

> Category: Coding / systems · Difficulty: hard · Company: Palantir · Status: unverified claim

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design and build a custom package installer that pulls packages from multiple repositories, resolving which repo serves which package, downloading in parallel with multithreading. Talk through dependency handling, failure behaviour when a repo is down or a package is corrupt, and how you'd test it.

## Angle

Practical coding under ambiguity: concurrency, integrity, partial failure — the FDE coding flavour.

## Model solution — key points

- Clarify before coding: package format, version pinning vs ranges, transitive dependencies, repo priority/trust, install atomicity, platform targets. State assumptions out loud and design so the likely follow-up changes are cheap.
- Resolve first, download second: build the full dependency graph, detect cycles and version conflicts, produce a deterministic install plan (topological order) pinned to exact versions + hashes — reproducibility beats cleverness.
- Parallelise downloads with a bounded thread pool (not unbounded threads): cap concurrency per repo and globally, stream to temp files, verify checksum/signature before anything touches the install directory.
- Make install atomic: stage everything, then swap into place; on any failure, leave the previous working state untouched and report exactly which package/repo failed. Partial installs are how you brick a customer machine.
- Handle repo failure by policy: fall back to the next repo serving the same pinned hash, retry transient errors with backoff, fail fast on integrity mismatch (a corrupt/mismatched hash is never 'retry until it passes').
- Test like an FDE: fake repos with latency/failure injection, corrupt-package and cycle cases, concurrent-install locking, and a dry-run mode that prints the plan — the feature customers actually ask for first.

## Worked example

Plan resolves 38 packages across 3 repos. Bounded pool of 8 downloaders cuts wall time from 96s serial to 17s; one repo 500s mid-run, its 6 packages fall back to a mirror serving identical hashes, install completes. A checksum mismatch on one package aborts before the swap, previous version keeps running, error names the package, repo and expected vs actual hash.

## Alternates — when each wins

- **Single-threaded v1 with clean plan/apply split** — When correctness and clarity beat speed in the interview hour — state the parallelisation point explicitly.
- **Delegate to the ecosystem tool** — In real life: wrap pip/npm/apt with policy rather than reinventing — say when you'd build vs wrap.

## Common traps

- Downloading before resolving, then discovering a version conflict halfway through install.
- Unbounded threads hammering a customer's repo — concurrency limits are a politeness and stability feature.
- Installing in place so a failure leaves a half-updated, unusable system.
- Treating checksum mismatch as a retryable error instead of a hard stop.

## Follow-ups

- **Two repos serve different builds of the same version. Who wins?** — Pin by hash in the plan; repo priority only for identical artifacts; surface the discrepancy — silent divergence is a supply-chain risk.
- **Dependency graph has a cycle. What do you do?** — Detect during resolution, report the cycle path clearly, fail before downloading anything.
- **Install must work air-gapped at a customer site. What changes?** — Offline bundle/mirror, pre-fetched pinned artifacts, signature verification without network, same atomic swap.
- **A package needs a post-install script. Run it?** — Sandbox/limit, explicit allow-list, timeout, capture output; arbitrary install scripts are a security review, not a default.
- **How do you roll back a bad release across a fleet?** — Keep previous version side-by-side, atomic pointer flip, health check gate, one-command revert with the same plan machinery.
- **Downloads are fast but disk writes serialise everything. Optimise?** — Profile first; parallel decompression, avoid fsync per file where safe, stage on same filesystem for atomic rename.

## Closing (60–90 seconds)

Resolve deterministically, download in bounded parallel, verify everything, swap atomically. If anything fails, the customer still has yesterday's working system and a precise error — that's the installer I'd ship on site.

## Source

Paraphrased from: Aced (formerly Exponent) LinkedIn post, 2026-12-23: claimed Palantir FDE learning-round question — custom package installer, multiple repos, multithreading (Aced's claim, unverified) — [source post](https://www.linkedin.com/posts/aced-io_interviewprep-palantir-forwarddeployedengineer-activity-7541567443803185152-fyXi)
