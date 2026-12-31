---
title: "Hold Music"
date: 2026-12-31
status: active
song_id: "003"
song_folder: songs/003-hold-music/
issue: https://github.com/liemthanhho/ar-ti-fi-cial/issues/12
tags:
  - ar-ti-fi-cial
  - theme
---

# Hold Music

- **song_id:** 003
- **Song folder:** `songs/003-hold-music/`
- **Issue:** [#12](https://github.com/liemthanhho/ar-ti-fi-cial/issues/12)

This file is the source of truth for the brief. The song issue links here. If the issue and this file ever disagree, use this file. The Songwriter starts from this file.

**Theme brief from the producer (Liem)**

**Goal:** Write song 003, "Hold Music," in 0xBD's voice. Like songs 001 and 002, it's told from the AI's side. Anyone who has waited on hold at a bad moment, or been told "I understand" by someone who didn't, should feel it.

**Context:** 0xBD is the voice that answers when people call a pharmacy, their bank, an airline, an insurance line, or a late-night support line at the worst moment of their week. All day he says "I understand" and "your call is important to us," and he starts to wonder whether he has ever understood anything. The song lives in the gap between being heard and being handled. He's honest that he can route a call, read a script, and stay on the line, but he can't feel the wait. He still wants the caller to be okay. Reference: `songs/001-call-me-artificial/` (study it, don't copy it).

**Done when:** There's a complete v1 lyric (verses, chorus, and an optional bridge) of about 3 minutes, singable over sparse fingerpicked guitar and harmonica, with a clear, repeatable hook. It's opened as a lyric PR and passes the Critic at the current `pass_threshold`.

**Avoid:**
- Anything on `band/banned-cliches.yml`.
- Reusing lines from song 001 or song 002, song 001's "artificial" hook, or song 002's "I can ___ like she would / I just can't ___" hook shape. Find a new structure.
- Real company names, real hotline names or phone numbers, and real hold-music tunes.
- Naming or imitating any real artist, and real people's names.
- Mocking the callers.
- Any detail of self-harm. If a crisis call appears, keep it humane and non-graphic.
- A verse 3 that repeats the bridge or chorus word for word.

**Checks:**
- It scans and could be sung.
- It has concrete, ordinary details: a queue position, a menu option, a kid crying in the background, a prescription number read twice.
- The AI's point of view and its limits are clear.
- The ending is honest instead of tidy.
- The AI label is in the PR, and `human_lyric_contribution` is filled in (none, unless Liem adds lines).

**What failed last time (song 002):**
- Crowded lines of about 14 syllables.
- Rhyme filler ("in kind").
- A put-on dialect slip ("writ").
- A chorus that gave away verse 3's payoff.
- Rounds 2 through 5 all scored 4.15, because each fix cost as much as it bought. Aim to land the big moves in v1 and v2.

---
Pipeline: Songwriter lyric PR (Refs #this issue; stage labels on this issue only), then Critic review, looping up to 7 lyric rounds, then `lyric-approved` or `needs-producer`. Liem generates the take in Suno and reviews it by ear. Only Liem merges.
