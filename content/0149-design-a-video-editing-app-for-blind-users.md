---
title: Design a video-editing app for blind users
group: Product Manager
order: 149
---
# Design a video-editing app for blind users

> Category: Product design / accessibility · Difficulty: hard · Company: — · Status: practice-style

> Status tags distinguish reported questions from practice-style questions. Reported company attributions are the source author's claim, not independently verified; nothing here is leaked material.

## Prompt

Design a video-editing product for blind creators. What is the core experience, what do you build first, and how do you validate it?

## Angle

Editing is timeline reasoning, not pixels: give creators a structured, audio-first model of their video they can manipulate confidently.

## Model solution — key points

- Start with creator jobs: trim dead air, reorder clips, add captions/music, check framing/lighting, publish — ranked by frequency and pain today.
- Represent the timeline as navigable structure: scenes, speech transcript with timestamps, audio levels and detected events, all screen-reader and voice navigable.
- Make transcript the editing surface: delete words to cut video, reorder paragraphs to reorder clips, with instant audio preview.
- Add AI assistance with consent and control: scene description, face/framing check, silence removal, auto-captions — each suggestion reviewable and undoable.
- Co-design with blind creators from day one; test with their screen readers, keyboards and workflows, not sighted simulations.
- Measure task completion without sighted help, time to publish, edit accuracy and creator retention — not feature count.

## Worked example

Illustrative MVP: import video → auto transcript + scene list → cut by deleting transcript text → silence trim → captions and loudness normalisation → publish, entirely keyboard/voice driven.

## Alternates — when each wins

- **Transcript-first editor for everyone** — Text-based editing also serves podcasters and speed editors — accessibility as wedge.
- **AI rough-cut service** — Upload and receive a reviewable rough cut when manual control is less important than speed.

## Common traps

- Bolting screen-reader labels onto a visual timeline and calling it accessible.
- Designing for blind users without blind creators in research and testing.
- AI auto-edits with no review, undo or explanation.
- Ignoring low-vision users who need magnification/contrast, a related but distinct need.

## Follow-ups

- **How do creators verify visual quality?** — AI framing/lighting/face detection described in audio, plus optional trusted-reviewer sharing.
- **Music and B-roll selection without seeing?** — Tagged libraries with audio previews and mood/tempo metadata, beat-aligned placement.
- **Collaboration with sighted editors?** — Shared project with comments anchored to transcript/time, accessible to both.
- **Platform accessibility APIs?** — Build on native screen-reader semantics; test across VoiceOver/TalkBack and desktop readers.
- **Monetisation without exploiting?** — Same creator pricing logic as mainstream tools; accessibility is the product, not a charity tier.
- **What would you cut from MVP?** — Effects/filters first; core cut/reorder/caption/publish loop is the product.

## Closing (60–90 seconds)

I would build an audio-and-transcript-first editing model, co-designed with blind creators, where every AI suggestion is reviewable — success is publishing independently, not feature parity with visual editors.

## Source

Paraphrased from: Aakash Gupta (LinkedIn post claiming research across 30 companies' PM case questions; this design prompt paraphrased, no company claimed for it) — [source post](https://www.linkedin.com/posts/all-30-companies-i-researched-ask-pm-case-activity-7425508621503070208-HcNl)
