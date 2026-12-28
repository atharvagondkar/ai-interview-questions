---
title: Using AI to fix slow expense review and missing receipts
group: AI Product Manager
order: 188
---
# Using AI to fix slow expense review and missing receipts

> Category: Fintech / agents · Difficulty: medium · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Month-end expense review is slow and receipts are often missing. How would you use AI to improve the workflow, what risks would you watch, and how would you measure success?

## Angle

Find where the days actually go before automating: in expense ops the bottleneck is usually chasing humans, not reading receipts.

## Model solution — key points

- Map the end-to-end flow (spend → capture → submit → manager approve → finance review → reimburse) and time each stage; quantify missing-receipt rate and where follow-ups stall.
- Attack capture at the moment of spend: card-transaction-triggered nudge, one-tap photo/email forwarding, OCR extraction of amount/date/vendor with confidence scores.
- Auto-match receipts to transactions and pre-fill expense lines; route only low-confidence or policy-exception items to humans.
- Add policy checks as explainable rules plus AI assistance (duplicate detection, out-of-policy categories), keeping finance as approver of record.
- Design for trust and audit: every AI-extracted field shows its source image/snippet, edits are logged, and nothing auto-approves above a value threshold.
- Measure cycle time to reimbursement, missing-receipt rate, touchless-processing rate, exception rate, employee/manager time saved and audit findings.

## Worked example

Illustrative: if ~40% of receipts are missing and each chase costs two reminders over five days, a same-day capture nudge plus OCR pre-fill can cut close time more than a smarter review model applied at month-end.

## Alternates — when each wins

- **Capture-first MVP** — Nudge + OCR pre-fill only, human approval unchanged — fastest measurable win.
- **Touchless close** — For low-value, in-policy, high-confidence items, straight-through processing with sampled audit.

## Common traps

- Automating finance review while ignoring upstream capture, where the delay is born.
- Auto-approving expenses on OCR confidence without audit trail or value limits.
- Treating receipt images as harmless data — they contain personal location/merchant details needing retention rules.
- Measuring model extraction accuracy instead of days-to-reimbursement.

## Follow-ups

- **Employees ignore nudges — next lever?** — Manager visibility, card controls, or submission deadlines tied to reimbursement speed; incentives beat reminders.
- **OCR misreads amounts — controls?** — Confidence thresholds, cross-check against card transaction amount, and human confirmation for mismatches.
- **How do you handle cash expenses with no card trail?** — Photo capture plus attestation, sampled audits, lower auto-approval limits.
- **Privacy/retention for receipt images?** — Minimise, encrypt, role-based access, retention aligned to tax/audit requirements.
- **Build vs buy OCR/document AI?** — Buy extraction, build workflow/policy differentiation; re-evaluate on accuracy per document type.
- **What would make you not use AI here?** — If volume is tiny or policy exceptions dominate, rules plus better UX beat an AI layer.

## Closing (60–90 seconds)

I would fix capture first, automate matching and pre-fill second, and keep humans approving exceptions — success is a faster, auditable close, not a cleverer receipt reader.

## Source

Paraphrased from: Anil Jaising (LinkedIn mock-interview post on AI product sense in financial services; paraphrased) — [source post](https://www.linkedin.com/posts/aniljaising_productmanagment-ai-pminterviews-activity-7471960559668588544-Xa5s)
