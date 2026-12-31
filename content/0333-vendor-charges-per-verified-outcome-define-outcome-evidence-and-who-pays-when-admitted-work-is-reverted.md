---
title: 'A vendor wants to charge per verified outcome for agent work — define the outcome, the evidence that admits it, and who pays when admitted work is reverted'
group: Latest — Dec 2026 update
order: 333
---
# A vendor wants to charge per verified outcome for agent work — define the outcome, the evidence that admits it, and who pays when admitted work is reverted

> Category: AI PM / pricing and vendor contracts · Difficulty: hard · Company: — · Status: practice-style

> Practice-style: not attributed to any company, not leaked material. Honesty labels: triggered by a practitioner seed post (Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9) whose outcome-pricing claim needs correction — Intercom Fin is priced per *outcome* (renamed from resolutions, March 2026), and an outcome includes assumed resolution when the customer goes silent plus procedure handoffs to humans, so "the vendor carries the risk the answer holds" overstates the risk transfer. The definition of resolved is the pricing model. Numbers below are labelled hypotheticals except the cited Fin terms.

## Prompt

A vendor proposes charging per verified outcome for agent work — support resolutions, resolved tickets, completed claims — instead of per seat or per token. You own the product decision. Define the outcome, the evidence that admits it for billing, dispute and audit handling, and who pays when admitted work is later reverted, reopened or overturned.

## Angle

Outcome pricing moves the argument from price to definition. The scored core: outcome definition per industry, evidence standard and attestation at admission, audit sampling, revocation/clawback, gaming defences (cherry-picking, outcome inflation, silence-as-success), and unit economics for both sides. Candidates who negotiate the headline price without interrogating the definition fail the question.

## Model solution — key points

- **Define the outcome as an admitted state, not an activity.** Support: customer confirms resolved, or no reopen within a stated window *and* no silent-give-up signal (abandonment after frustration markers is not resolution). Claims: decision survives audit/appeal window. Code: change admitted and not reverted within window. Each definition names the state, the window, and the exclusions.
- **Evidence standard and attestation.** Every billed outcome carries an evidence bundle: inputs, agent/model version, actions taken, authority exercised, customer-visible result, timestamp — signed at admission. Billing settles on attested, un-revoked outcomes only; no bundle, no bill.
- **Silence and handoffs priced explicitly.** Assumed resolution (customer goes silent) and procedure handoffs to humans are either excluded, discounted, or capped as a share of billed outcomes. Worked trap: at \$0.99/outcome with 30% assumed resolutions and 10% handoffs, effective price per verified resolution is \$0.99/0.60 = \$1.65.
- **Revocation and clawback.** Reopen/revert/overturn inside the window refunds or credits automatically, with interest-free but automatic mechanics — not a dispute the buyer must file per case. Outside the window, shared-risk terms stated in advance.
- **Audit sampling and dispute handling.** Buyer samples billed outcomes (deterministic sampling, vendor cannot predict), measures verified share and evidence quality; contract sets tolerance bands, true-up payments, and termination/step-in rights if verified share falls below floor. Disputes resolved against the bundle, not against recollections.
- **Gaming defences.** Cherry-picking easy cases (measure case-mix, require coverage of hard segments or price by segment), outcome inflation (splitting one resolution into many billable outcomes — cap once per conversation/case), deflection theatre (closing fast, reopening later — window + reopen clawback), and definition drift (vendor redefines outcome mid-contract — definition versioned, changes need buyer sign-off).
- **Unit economics both sides.** Buyer: effective price per verified outcome vs fully-loaded human cost, including audit and dispute overhead. Vendor: cost per attempt, success rate needed at the price, risk premium for clawback — a price the vendor cannot profitably serve will be gamed or abandoned, so sustainable margin is a buyer interest too.
- **Risk allocation stated plainly.** Vendor carries no-answer/no-fee and reopen risk; buyer carries definition risk unless silence/handoff terms are fixed. The contract's job is to move definition risk to whoever controls the definition — and to make that visible.

$$ \text{effective price} = \frac{\text{price per billed outcome}}{\text{verified share}} \qquad \text{net settlement} = \text{price} \times (\text{admitted} - \text{revoked in window}) $$

$$ \text{vendor margin/outcome} = \text{price} \times (1 - \text{revocation rate}) - \frac{\text{cost per attempt}}{\text{success rate}} $$

## Diagram

```text
Agent attempt -> candidate outcome + evidence bundle
   |
   v
Admission: definition met? evidence signed? exclusions checked?
   |-- No: no bill (no-answer, human requested, definition unmet)
   |-- Silence / handoff: excluded, discounted, or capped share
   v
Billed outcome (attested) -- audit sampling by buyer
   | reopen / revert / overturn in window
   v
Revocation -> automatic credit/clawback, verified-share true-up
Definition versioned; changes require buyer sign-off
```

## Worked example

Hypothetical, using real Fin-style terms as the trap: vendor quotes \$0.99 per outcome, seats extra. Pilot audit of 2,000 billed outcomes: 58% customer-confirmed or clean-window resolutions, 27% assumed resolutions (silence), 10% procedure handoffs, 5% reopened inside 7 days (refunded). Verified share after refunds ≈ 58/95 ≈ 61% of net billed; effective price ≈ \$0.99/0.61 ≈ \$1.62 per verified resolution vs \$2.10 fully-loaded human cost — still cheaper, but the margin is 23%, not the 53% the headline implied, before audit overhead. Contract response: silence outcomes discounted 70% or excluded after frustration-signal screening, handoffs billed at human-assist rate not resolution rate, verified-share floor 75% with true-up, definition frozen at version 1.0, monthly deterministic audit sample of 400. Vendor accepts a higher headline (\$1.10) on the cleaner definition — both sides prefer a price that survives audit.

## Alternates

- **Per-seat / per-token with quality SLA:** predictable, but buyer carries all outcome risk; reasonable when outcome definition is genuinely contested (clinical, legal advice).
- **Hybrid:** platform fee + per-verified-outcome with cap/collar; shares volume risk, keeps definition discipline.
- **Gainshare on measured savings:** strongest alignment, hardest attribution; needs baseline and audit both sides trust.

## Traps

- Accepting "per resolution" language when the contract metric is per outcome including silence and handoffs.
- No evidence bundle: billing on vendor dashboards the buyer cannot reconstruct.
- Clawback by manual dispute only — friction guarantees most revocations never get claimed.
- Uncapped outcomes per conversation/case; outcome splitting.
- Case-mix blindness: vendor serves easy segments, buyer keeps hard ones, average cost rises.
- Definition drift mid-contract; audit sampling the vendor can predict or pre-clean.
- Price so low the vendor must game to survive.

## Follow-ups

- Customer silence: when is it satisfaction, when is it give-up? What signals separate them?
- Outcome window length: who does a longer window help, and how do you price it?
- Vendor wants your data to improve the model: how does that change price and risk?
- Verified share falls below floor two months running: contractual ladder before termination?
- Apply the same contract to coding agents: what is a verified outcome, what is a revert?

## Rubric (/100)

- Outcome definition per industry, exclusions, window: 25
- Evidence bundle, attestation, audit sampling, disputes: 20
- Revocation/clawback mechanics: 15
- Gaming defences (cherry-pick, splitting, silence, drift): 20
- Unit economics both sides, effective-price maths: 15
- Stat/term hygiene (per outcome not per resolution, definition risk): 5

## Closing

Per-outcome pricing is admission pricing: you pay for work admitted on evidence, and you stop paying when admission is revoked. Negotiate the definition, the evidence and the clawback — the headline price is the last number, not the first.

## Sources

- Seed trigger: Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9 — outcome-pricing claim corrected as labelled.
- Primary: Intercom pricing — Fin $0.99 per outcome, outcome includes assumed resolution and procedure handoff, renamed from resolutions March 2026. https://www.intercom.com/pricing
- Primary: AAIF "Turns One" (9 Dec 2026) for adoption-claim hygiene. https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents
- Cross-site companions: admission waist product decision, https://atharvagondkar.github.io/ai-pm-syllabus/0526-the-admission-waist-as-a-product-decision-intent-generation-admission-and-running-verification-capacity-no-review.html ; admission gate in code, https://atharvagondkar.github.io/ai-engineering-syllabus/0557-building-the-admission-gate-in-code-evidence-bundles-signed-approval-attestations-and-no-review-merge-tiers.html ; admission plane, https://atharvagondkar.github.io/system-design-syllabus/0536-design-the-admission-plane-for-agent-generated-change-verification-capacity-evidence-store-signed-attestations.html ; paired interview question, https://atharvagondkar.github.io/ai-interview-questions/0332-agents-generate-10x-pull-requests-review-wait-tripled-no-review-merges-design-the-admission-waist.html
