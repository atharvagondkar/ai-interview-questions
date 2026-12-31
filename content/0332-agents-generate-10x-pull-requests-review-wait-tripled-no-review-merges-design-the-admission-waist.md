---
title: 'Your agents generate 10× the pull requests, review wait has tripled, and leadership wants no-review merges — design the admission waist'
group: Latest — Dec 2026 update
order: 332
---
# Your agents generate 10× the pull requests, review wait has tripled, and leadership wants no-review merges — design the admission waist

> Category: AI PM / agent platform design · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9); its four-stage frame is a synthesis, and its statistics need corrections a strong candidate should know — AAIF 89% is use-or-evaluating MCP, Uber background agents are ~15% of PRs (not most), MCP signed identity is roadmap not protocol, Fin is per outcome not per resolution. GitHub/LinearB/Faros numbers are vendor telemetry, correlational, denominator-sensitive. Sizing below is a labelled hypothetical. This question assumes slop metrics and eval gates from the anti-slop factory (0251), tiered CI gates (0208) and review-queue design (0211); the scored core is the admission waist itself.

## Prompt

Your coding agents now generate 10× the pull requests of last year. Review pickup wait has tripled, merged throughput is flat, and leadership proposes no-review merges "to keep up with the agents". Design the system and the policy: what gets admitted without human review, on what evidence, who signs, and what happens to generation when admission saturates?

## Angle

Refuse the false binary (review everything vs review nothing). Name the four stages — intent → generation → **admission** → running — identify verification capacity as the scarce resource, budget it with queueing maths, tier admission by evidence, make signed approval the accountability artefact, and throttle generation with backpressure. Candidates who only propose "more reviewers" or "AI reviews AI" miss the waist.

## Model solution — key points

- **Diagnose with denominators.** Pickup wait (open → first review) vs review duration vs time-in-review are different metrics; vendor figures (LinearB p75 pickup 17.6h agentic vs 3.4h unassisted; Faros median time-in-review +441.5% low- vs high-adoption) are customer-base telemetry, correlational. Your own funnel: generated → admitted → merged → escaped, per tier.
- **Budget verification capacity.** $\rho = \lambda / (c\mu)$ per tier; human tiers at $\rho \lesssim 0.7$ or wait explodes. State the honest reviewer number for mandatory-review classes instead of pretending AI review abolishes it.
- **Tier admission by risk and evidence.** Tier 0 auto-admit: proven low-risk classes (docs/tests/config), deterministic checks with seeded-fault catch rates, sampled human audit, automatic demotion on escape-rate breach. Tier 1 sampled review, sampling deterministic on bundle hash. Tier 2 mandatory named human sign-off: payments, auth, migrations, irreversible actions. No-review is a tier with entry/exit criteria, not an absence of process.
- **Evidence bundle + signed attestation.** Admission binds diff hash, check/eval results, policy version, agent identity and approver; merge path verifies signature and hash match. Changed diff after approval = re-earn admission. Signature without reconstructable evidence is theatre.
- **Backpressure on generation.** WIP limits and admission tokens keyed to queue depth and pickup p75; queue at intent (nothing goes stale) rather than as ageing PRs with expiring evidence.
- **Identity honesty.** MCP today: human-in-loop SHOULD, annotations untrusted, OAuth names user/client, signed agent identity is roadmap. Approval enforcement lives in host/gateway/CI policy — say so; do not design on protocol guarantees that do not exist.
- **Metrics and kill thresholds.** Review minutes per admitted change, pickup wait p50/p75, % admitted without human review by tier, escape rate by tier, sampled-audit disagreement, seeded-fault catch rate. Pre-commit demotion and generation-throttle thresholds.
- **Answer leadership directly.** No-review merges for proven classes: yes, already in Tier 0. Blanket no-review: converts review wait into incidents and reverts, i.e. pays the same capacity later at higher price, with customers as the sampled audit.

$$ \rho_t = \frac{\lambda_t}{c_t \mu_t} \qquad \text{human reviews/week} = \lambda \left( \frac{s_1}{1} \cdot f_1 + f_2 \right) \;\; \text{for tier fractions } f_1, f_2 \text{ and sample rate } s_1 $$

## Diagram

```text
Intent -> Generation (10x, cheap) --backpressure tokens--+
             | candidates                                  |
             v                                             |
        ADMISSION WAIST (verification capacity = scarce)   |
          Tier 0 auto-admit: proven class, checks, audit   |
          Tier 1 sampled review: evidence bundle + sign    |
          Tier 2 mandatory: named human signs attestation  |
             | verify signature + diff hash at merge       |
             v                                             |
        Running estate -- escape/revert --> demote tier ---+
```

## Worked example

Hypothetical: 200 → 2,000 candidate PRs/week, 25 reviewer-hours/week. Review-everything needs $\rho = 10$ at old staffing — impossible; blanket no-review admits unknown escapes. Tiered: 50% Tier 0 (5% audit), 35% Tier 1 sampled 1-in-4, 15% Tier 2 mandatory. Human reviews $= 2000 \times (0.5 \times 0.05 + 0.35/4 + 0.15) = 2000 \times 0.2625 = 525$/week — still above old load, so the candidate must also widen Tier 0 only as catch rates prove out, add reviewers for Tier 2, and cap generation WIP so candidates queue at intent. Naming that residual gap, instead of hiding it, is the senior move.

## Alternates

- **AI-reviews-AI as the waist:** judge models as one check inside the bundle, with deterministic floor and sampled human audit — acceptable. Judge as signer for Tier 2: not acceptable (correlated failure, no accountability).
- **Smaller PRs / spec-first generation:** reduces $\lambda$ of junk and review minutes per change; complementary, not a substitute for tiering.
- **Merge queue alone:** serialises admitted changes; does not decide admission. Necessary plumbing, wrong layer for this question.

## Traps

- Quoting "89% run MCP in production", "most Uber PRs are background-agent", or Faros +31% as a share of unreviewed merges — all wrong as stated; interviewers plant these.
- Treating pickup wait as review duration, or relative rises as probabilities.
- No-review tier with no entry criteria, no sampled audit, no demotion rule — tier creep guaranteed.
- Approval recorded without evidence bundle; diff changes after approval and merges anyway.
- Backpressure missing: generation floods, evidence expires, re-check storms.
- Fail-open Tier 2 when the gate is down.

## Follow-ups

- Escape rate in Tier 0 doubles overnight: what fires automatically, what do you investigate first?
- A regulator asks who approved a specific change 8 months ago: walk the attestation chain.
- Judge model and generator share a vendor: how do you bound correlated failure?
- Leadership cuts reviewer headcount 30%: which tier boundaries move, what do you refuse to move?
- How do you price internal agent usage so teams internalise admission cost?

## Rubric (/100)

- Four-stage frame + verification capacity as scarce resource, queueing maths: 25
- Tier design with entry/exit evidence, sampled audit, demotion: 25
- Evidence bundle, signed attestation, identity/MCP honesty: 20
- Backpressure and generation throttling: 10
- Metrics, thresholds, leadership answer: 10
- Stat hygiene (denominators, vendor/correlation labels, corrections): 10

## Closing

Generation scaled; admission is the product. The waist — tiered, evidenced, signed, backpressured — is how 10× generation becomes admitted value instead of inventory, rubber-stamps or incidents.

## Sources

- Seed trigger: Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9 — frame; statistics corrected in honesty labels.
- Primary: MCP tools/authorization https://modelcontextprotocol.io/specification/draft/server/tools ; AAIF https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents
- Vendor telemetry (labelled): LinearB https://linearb.io/library/engineering-benchmarks-and-research ; Faros https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways ; Ramp https://builders.ramp.com/post/why-we-built-our-background-agent ; Uber https://www.uber.com/ie/en/blog/uber-swe-benchmark/
- Cross-links: [anti-slop factory](0251-your-ai-software-factory-ships-faster-every-month-and-quality-is-quietly-rotting-design-th.html), [tiered CI eval gates](0208-design-tiered-cicd-eval-gates-that-actually-block-bad-merges.html), [review queue without rubber-stamping](0211-design-a-human-review-queue-that-does-not-degrade-into-rubber-stamping.html).
- Companions: https://atharvagondkar.github.io/ai-pm-syllabus/0526-the-admission-waist-as-a-product-decision-intent-generation-admission-and-running-verification-capacity-no-review.html ; https://atharvagondkar.github.io/ai-engineering-syllabus/0557-building-the-admission-gate-in-code-evidence-bundles-signed-approval-attestations-and-no-review-merge-tiers.html ; https://atharvagondkar.github.io/system-design-syllabus/0536-design-the-admission-plane-for-agent-generated-change-verification-capacity-evidence-store-signed-attestations.html
