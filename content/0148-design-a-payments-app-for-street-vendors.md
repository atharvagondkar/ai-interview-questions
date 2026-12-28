---
title: Design a payments app for street vendors
group: Product Manager
order: 148
---
# Design a payments app for street vendors

> Category: Product design · Difficulty: hard · Company: — · Status: interviewer-published

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a payments product for street vendors in India. Who exactly are you designing for, what do you build first, and how do you know it works?

## Angle

Design for the vendor's day — cash flow, trust, connectivity and language — not for a smartphone-native office worker.

## Model solution — key points

- Segment vendors: cart vs stall vs mobile, ticket size, smartphone/UPI literacy, language, and who currently holds their money.
- Map the day: sourcing on credit, peak-hour rush, making change, end-of-day reconciliation, theft/loss risk and supplier payments.
- Pick the wedge pain: instant confirmation without a smartphone (soundbox-style), zero-fee acceptance, or next-day settlement certainty.
- Design for constraints: low connectivity, shared devices, vernacular voice confirmation, large tap targets, offline queueing with clear states.
- Build trust mechanics: instant audio/visual confirmation, daily summary in their language, easy dispute path, transparent fees (or explicit zero-fee).
- Plan distribution: onboarding via distributor/wholesaler networks, assisted KYC, and incentives that survive after subsidies end.
- Measure activation (first 10 transactions), weekly active vendors, transaction success rate, settlement complaints and retention by cohort.

## Worked example

Illustrative MVP: QR acceptance with loud vernacular confirmation and an end-of-day voice summary, onboarded through the wholesaler who already extends the vendor credit — trust borrowed from an existing relationship.

## Alternates — when each wins

- **Credit-led wedge** — Start with working-capital credit using transaction history as underwriting.
- **Supplier-payments wedge** — Own the vendor's outflow side first if acceptance is already commoditised.

## Common traps

- Designing a generic consumer wallet and relabelling it for vendors.
- Assuming constant connectivity, English literacy and a personal smartphone.
- Ignoring settlement timing — vendors live on daily cash flow.
- Growth plan of ads instead of on-ground distribution and assisted onboarding.

## Follow-ups

- **Vendors fear tax visibility — response?** — Be honest about compliance, show records as a benefit (credit history, loans), never promise invisibility.
- **How do you monetise if acceptance is free?** — Adjacent services: credit, insurance, supplier payments, float/settlement products — with consent.
- **Fraud: fake payment screenshots?** — Confirmation must come from your device/channel, not the customer's screen; educate and design for it.
- **Competitor QR already on the cart — why switch?** — Solve their top pain better (settlement speed, confirmation, support in language) and interoperate.
- **What breaks at festival peak volume?** — Success rate, confirmation latency and support load; load-test and staff for peaks.
- **Success metric after 6 months?** — Retained weekly-active vendors transacting without incentives, by cohort.

## Closing (60–90 seconds)

I would start from the vendor's cash-flow day, wedge on trusted instant confirmation in their language, distribute through existing relationships, and judge success by retained transacting vendors, not downloads.

## Source

Paraphrased from: Malay Krishna (LinkedIn post by a PM hiring manager on how product sense is assessed; paraphrased) — [source post](https://www.linkedin.com/posts/malay-krishna_as-a-pm-hiring-manager-who-has-taken-over-activity-7526960059738816512-8kmA)
