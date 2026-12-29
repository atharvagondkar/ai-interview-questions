---
title: 'Customer demands model-swap and portability proof before signing: design the evidence pack'
group: Forward Deployed Engineering
order: 272
---
# Customer demands model-swap and portability proof before signing: design the evidence pack

> Category: Forward deployed / portability proof · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Practice-style items are not attributed to any company; nothing here is leaked material. Author claims in sources are unverified.

## Prompt

You are the forward-deployed engineer/PM on an enterprise agent deployment. The customer's procurement and security teams will not sign until you prove they are not locked in: they want the agent to run on a second model provider, evidence that instructions, skills and evals export cleanly, and a swap rehearsal in their environment. Sales has already implied 'swap the model anytime, the harness stays'. Design what you actually deliver: the portability evidence pack, the swap rehearsal protocol, what you refuse to promise, and how you sequence it against the pilot without stalling the deal or over-claiming.

## Angle

sell measured portability with a rehearsal and an export pack, never plug-and-play

## Model solution — key points

- Correct the sales claim early and in writing, without killing the deal: the honest position is layered portability. Instructions, skill bodies, eval sets, traces and permission policy export and travel; tool-call formats, compaction thresholds, skill-trigger tuning, stop calibration and compensating scaffolding are model-coupled and need re-tuning. The seed claim itself is hedged ('without necessarily rebuilding'); your job is to replace the slogan with a measured number for this customer's workload.
- Build the evidence pack around their tasks, not your demo: a golden set drawn from the customer's real workflows (with their data-handling rules), run under the current model and the candidate second provider with the harness frozen, then with model-coupled knobs re-tuned. Report success, cost per successful task, intervention rate, latency and failure classes sliced by task type for both columns. The frozen column prices lock-in; the re-tuned column prices the exit.
- Export pack as a deliverable, tested not asserted: instructions, skills, eval sets, permission policy and trace schemas in documented open formats where they exist (for example AGENTS.md-style instruction files, skill folders), plus a manifest of what does not export cleanly and why. Prove it by importing the pack into a clean environment in front of the customer — an export that has never been re-imported is a claim, not evidence.
- Swap rehearsal protocol in their environment: shadow mode first (candidate model replays live or recorded traffic, side effects sandboxed or idempotent), then canary by cohort with pre-committed gate deltas and rollback to the prior model-plus-knobs bundle, then a timed deprecation drill — 'provider X disappears in 90 days' — measuring calendar time and engineer-days to full swap. The drill result, not the architecture diagram, is the portability proof procurement can file.
- Security and compliance surface of the second provider: data residency, retention, subprocessors, credential handling and audit logging must be re-approved for the alternate route; a swap that violates their policy is not an exit. Include the alternate provider in the security review now, while leverage exists, rather than discovering during an incident that the exit ramp is non-compliant.
- Contract language that matches evidence: export rights, eval-set ownership, notice periods for model deprecation, assistance obligations during a swap, and pricing protection if a forced migration occurs. Refuse absolute promises ('any model, no quality change, zero effort') and offer bounded ones ('swap rehearsed annually, residual delta within agreed band on the golden set, re-tune effort estimated from the last drill'). Bounded promises survive contact with reality; absolute ones become disputes.
- Sequencing against the pilot: do not gate pilot value on full portability proof, and do not defer proof until after signature when leverage vanishes. Parallel tracks — pilot on the primary model delivering value, evidence pack and shadow swap built alongside, rehearsal before contract signature or as a contractual milestone with remedies. Report progress as measured deltas and drill timings, and keep sales, the customer champion and security aligned on the same numbers.

## Diagram

```text
Customer golden set, frozen-harness swap
        |
        v
Re-tuned swap: residual delta + exit cost
        |
        v
Export pack re-imported clean + timed drill
        |
        v
Bounded contract claim; pilot in parallel
```

## Worked example

Hypothetical numbers, labelled as such: customer golden set 300 tasks from their support workflows. Frozen-harness swap to provider B: success 82% to 74%, concentrated in long multi-tool tasks; format retries and compaction timing account for most of the gap. After re-tuning model-coupled knobs (edit-format adapter, compaction threshold, two skill descriptions, stop rules): 80.5%, inside the pre-agreed 2-point band, cost per successful task 18% lower, latency similar. Export pack re-imported into a clean tenant in 40 minutes; timed deprecation drill: 6 engineer-days end to end. Contract records the band, the annual rehearsal, export ownership and deprecation notice. Procurement signs with eyes open: not plug-and-play, but a priced, rehearsed exit — which is what 'no lock-in' actually means.

## Alternates

- **Single-provider commitment with price/deprecation protections.** Wins when the customer values depth of co-design over exit optionality and accepts contractual rather than technical protection; loses if procurement's lock-in concern is genuine rather than a negotiating lever.
- **Multi-model routing from day one.** Wins when workloads naturally split across providers and both routes stay warm and measured; loses on operational complexity and doubled re-tuning surface if adopted only to look portable.

## Traps

- Repeating sales' plug-and-play claim in the room to keep momentum; the rehearsal will contradict it in front of the customer.
- Proving portability on your demo tasks instead of the customer's golden set; their workload shape is where couplings hide.
- Handing over an export archive that has never been re-imported anywhere.
- Forgetting the second provider's security/data-residency approval, making the exit ramp unusable when needed.
- Sequencing proof after signature, when neither side has leverage or urgency left.

## Follow-ups

**1. Customer insists on a contractual guarantee of zero quality loss on swap. Response?**
Refuse the absolute, offer the bounded version: golden-set band, rehearsal cadence, remedies if the band is missed, and the drill evidence. Explain that zero-loss guarantees across model co-designs are not honestly offerable by anyone.

**2. Provider B is their mandated cloud's model. What changes?**
Deployment, residency and credential paths simplify, but the protocol is identical: frozen vs re-tuned columns, export re-import, drill timing. Mandated does not mean measured.

**3. Pilot is slipping; sales wants the rehearsal dropped. Trade-off?**
Shrink, don't drop: smaller golden set, shadow-only swap, export re-import kept. Dropping proof entirely converts a schedule problem into a trust and renewal problem.

**4. How do you price the re-tuning effort commercially?**
From drill data: engineer-days by knob category, offered as included rehearsal plus capped migration assistance, so portability has a known price instead of an open-ended fear.

**5. What if the swap delta cannot reach the agreed band?**
Say so with sliced evidence, identify which task families block, and offer options: keep those on provider A (hybrid routing), invest in harness decoupling, or renegotiate the band — before signature, not after.

**6. Who owns the golden set and traces after exit?**
The customer, contractually, in exportable formats; your retention is limited to what they approve. Eval ownership is the difference between an exit and a hostage negotiation.

## Rubric (/100)

| Criterion | Points |
|---|---:|
| Honest layered-portability framing | 25 |
| Evidence pack on customer golden set | 25 |
| Export re-import + swap rehearsal/drill | 20 |
| Contract bounds + pilot sequencing | 20 |
| Commercial honesty + communication | 10 |

## Closing

The core move is to replace a slogan with a measurement. Sales implied swap-anytime; the honest position is layered portability — instructions, skills, evals and policy travel, while tool formats, compaction thresholds, trigger tuning and stop calibration are model-coupled and need re-tuning. So I build the evidence pack on the customer's own golden set: frozen-harness swap to price the lock-in, re-tuned swap to price the exit, sliced by task type with cost per successful task. The export pack gets re-imported into a clean environment in front of them, the second provider goes through security review while leverage exists, and a timed deprecation drill turns portability into calendar days and engineer-days. Contract language then matches the evidence — bounded bands, annual rehearsal, export ownership — and the pilot runs in parallel so value is not gated on proof. That is what no-lock-in actually looks like when it is real.

## Source & status

- Status: practice-style — derived from the source posts below; not claimed as asked at any company.
- Practice-style question built from Prince Goutam, LinkedIn post 2026-12-24 (seed: hedged model-swap/harness-remains claim) and the counter-argument from handle quandang13, 2026-04-17 (harnesses are model co-designs; display name unverified). No company attribution; author claims unverified.
- Source: https://lnkd.in/p/dXjWMdHW
