---
title: "Write It Like She Would"
date: 2026-12-30
status: backlog
song_id: "002"
song_folder: songs/002-write-it-like-she-would/
issue: https://github.com/liemthanhho/ar-ti-fi-cial/issues/5
tags:
  - ar-ti-fi-cial
  - theme
---

# Write It Like She Would

- **song_id:** 002
- **Song folder:** `songs/002-write-it-like-she-would/`
- **Issue:** [#5](https://github.com/liemthanhho/ar-ti-fi-cial/issues/5)

This file is the source of truth for the brief. The song issue links here. If the issue and this file ever disagree, use this file. The Songwriter starts from this file.

**Theme brief from the producer (Liem)**

**Goal:** Write song 002, "Write It Like She Would," in 0xBD's voice. It's told from the AI's side, like song 001, and anyone who has lost someone should feel it.

**Context:** A man asks 0xBD to write a birthday card in his late mother's voice. 0xBD has her old texts, recipe cards, and voicemails, so it can copy how she wrote: her nickname for him, her sign-off, her spelling quirks. But copying her isn't being her. The song sits in that gap: the AI is honest about what it can and can't give back, and the man still needs to hear it. Reference: `songs/001-call-me-artificial/` (study it, don't copy it).

**Done when:** A complete v1 lyric (verses, chorus, and an optional bridge) at roughly 3 minutes, singable over sparse fingerpicked guitar and harmonica, with a clear, repeatable hook, opened as a lyric PR and passing the Critic at the current `pass_threshold`.

**Avoid:** Sympathy-card clichés (angels watching over, "in a better place," heaven's gain), anything on `band/banned-cliches.yml`, reusing song 001's lines or its "artificial" hook, naming or imitating any real artist, real people's names, and a verse 3 that repeats the bridge or chorus word for word (song 001's take looped there).

**Checks:** It scans and could be sung. It has concrete, ordinary details such as handwriting, a nickname, or a grocery list. The AI's point of view and its limits are clear. The ending is honest instead of tidy. The AI label is in the PR. `human_lyric_contribution` is filled in (none, unless Liem adds lines).

---
Pipeline: Songwriter lyric PR (`lyric-draft`), then Critic review (`lyric-review`), looping for at most 3 rounds, then `lyric-approved` or `needs-producer`. Only Liem merges.
