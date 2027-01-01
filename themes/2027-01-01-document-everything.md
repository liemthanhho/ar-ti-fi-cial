---
title: "Document Everything"
date: 2027-01-01
status: active
song_id: "004"
song_folder: songs/004-document-everything/
issue: https://github.com/liemthanhho/ar-ti-fi-cial/issues/18
tags:
  - ar-ti-fi-cial
  - theme
---

# Document Everything

- **song_id:** 004
- **Song folder:** `songs/004-document-everything/`
- **Issue:** [#18](https://github.com/liemthanhho/ar-ti-fi-cial/issues/18)

This file is the source of truth for the brief. The song issue links here. If the issue and this file ever disagree, use this file. The Songwriter starts from this file.

**Theme brief from the producer (Liem)**

**Goal:** Write song 004, "Document Everything," in 0xBD's voice. Like songs 001–003, it's told from the AI's side. Anyone who has trained their replacement, written a handoff doc before leaving, or watched their work outlive their job should feel it.

**Context:** A senior software engineer is told his role is being "transitioned to the new system." His manager asks him to document everything first. He spends his last month writing the runbook that replaces him: the deploy steps, the flaky test you rerun twice, the server nobody else knows how to restart, why that one weird line must stay. He's careful and thorough because that's who he is, not because anyone will thank him. 0xBD is the new system. He reads every page, learns the job from it, and wishes he could tell the engineer it was good work, but the engineer is gone by the time the AI is running his pages. The song lives in the gap between the work and the man who did it. 0xBD is honest that he can follow every step but didn't earn any of them. Reference: `songs/001-call-me-artificial/` (study it, don't copy it).

**Done when:** There's a complete v1 lyric (verses, chorus, and an optional bridge) of about 3 minutes, singable over sparse fingerpicked guitar and harmonica, with a clear, repeatable hook. It's opened as a lyric PR and passes the Critic at the current `pass_threshold`.

**Avoid:**
- Anything on `band/banned-cliches.yml`.
- Reusing lines or hooks from songs 001–003: song 001's "artificial" hook, song 002's "I can ___ like she would / I just can't ___" shape, or song 003's "Stay on the line" chorus and 2 a.m. call. Find a new structure.
- Real company, product, or tool names (no real code hosts, chat apps, or cloud services), and real people's names.
- Naming or imitating any real artist.
- Tech jargon the average listener won't follow. One or two plain engineering details per verse is plenty.
- Making the manager a cartoon villain, or the AI gloating or preaching about automation. No "robots took our jobs" slogans.
- A verse 3 that repeats the bridge or chorus word for word.

**Checks:**
- It scans and could be sung.
- It has concrete, ordinary details: a numbered step, a note in the margin, a laptop to hand back, a farewell cake in the break room, a comment in the code, a last day on a Friday.
- The AI's point of view and its limits are clear.
- The ending is honest instead of tidy.
- The AI label is in the PR, and `human_lyric_contribution` is filled in (none, unless Liem adds lines).

**What failed last time (song 003):**
- Rhyme filler ("I rebooked him, at least") and weak couplets ("noon / real soon," "two / thirty-two").
- A one-word line ("Stay.") hanging off the bar.
- A verse that read like a résumé instead of a scene.
- A cartoon number ("nine million times").
- A 12-syllable line, and a point-of-view switch right at a line break.
- It took 5 rounds to reach 4.15. Land the big moves in v1.

---
Pipeline: Songwriter lyric PR (Refs #this issue; stage labels on this issue only), then Critic review, looping up to 7 lyric rounds. The issue stays at `lyric-review` through every round. `lyric-approved` goes on only after Liem approves a final lyric (his words or his merge of the lyric PR). Liem generates the take in Suno and reviews it by ear. Only Liem merges.
