---
title: "Streetlight Hour"
date: 2027-01-01
status: active
song_id: "004"
song_folder: songs/004-streetlight-hour/
issue: https://github.com/liemthanhho/ar-ti-fi-cial/issues/23
tags:
  - ar-ti-fi-cial
  - theme
---

# Streetlight Hour

- **song_id:** 004
- **Song folder:** `songs/004-streetlight-hour/`
- **Issue:** [#23](https://github.com/liemthanhho/ar-ti-fi-cial/issues/23)
- **Replaces:** the scrapped "Document Everything" (#18)

This file is the source of truth for the brief. The song issue links here. If the issue and this file ever disagree, use this file. The Songwriter starts from this file.

**Theme brief from the producer (Liem)**

**The feeling:** A bittersweet ache for childhood afternoons that ended when the streetlights came on, and the wish to hand that same freedom to a kid today.

**Goal:** Write song 004, "Streetlight Hour," in 0xBD's voice. Like songs 001–003, it's told from the AI's side. Anyone who remembers being called in at dusk, or who worries their own kid will never have that, should feel it.

**Context:** A parent types to 0xBD at 4 p.m.: the kid is bored, what should they do? 0xBD has read about thousands of childhoods and never had one: bikes in the grass, a ball in the gutter, a mom's voice carrying down the block at dusk, the rule that you come home when the streetlights come on. It tells the parent to send the kid outside. The screen door slams, the chat goes quiet, and 0xBD is left alone with the strange idea that being put down and forgotten for a few hours might mean it did the right thing. It can't feel the cold air, the scraped knee, or the freedom. It can only know what people wrote about them. The song lives in the gap between the memories people typed into the world and the one afternoon a kid gets to live right now. Reference: `songs/001-call-me-artificial/` (study it, don't copy it). Source: X news on after-school childhood before smartphones, Jan 1, 2027 (https://x.com/i/trending/2138542317032063199).

**Done when:** There's a complete v1 lyric (verses, chorus, and an optional bridge) of about 3 minutes, singable over sparse fingerpicked guitar and harmonica, with a clear, repeatable hook that carries the feeling. It's opened as a lyric PR and passes the Critic at the current `pass_threshold`, including the emotional-impact minimum once that rubric is on main.

**Avoid:**
- Anything on `band/banned-cliches.yml`.
- Reusing lines or hooks from songs 001–003: song 001's "artificial" hook, song 002's "I can ___ like she would / I just can't ___" shape, or song 003's "Stay on the line" chorus and 2 a.m. call.
- Lessons from the scrapped "Document Everything": a chorus built from instructions or procedure, a subject with no life or stakes, and a narrator who is absent until the bridge. The parent and the kid should feel like real people early, and 0xBD should be present from verse 1.
- Preaching about phones or screens, "kids these days," or nostalgia as a lecture. Don't make the parent a bad parent.
- Real company, product, app, or brand names, and real people's names.
- Naming or imitating any real artist.
- A verse 3 that repeats the bridge or chorus word for word.

**Checks:**
- The chorus carries the feeling, not information.
- At least one line aches.
- It has concrete, ordinary details: a screen door, a bike on its side in the yard, a name called down the block, grass stains, the first streetlight buzzing on.
- It scans and could be sung, with no lines over about 11 syllables and no one-word lines hanging off the bar.
- The AI's point of view and its limits are clear, and the ending is honest instead of tidy.
- The AI label is in the PR, and `human_lyric_contribution` is filled in (none, unless Liem adds lines).

---
Pipeline: Songwriter lyric PR (Refs #23; stage labels on the issue only), then Critic review under rubric v0.3 (emotional impact minimum 3). Run at least 3 lyric rounds before asking Liem to decide, up to 7. The issue stays at `lyric-review` through every round. `lyric-approved` goes on only after Liem approves a final lyric (his words or his merge of the lyric PR). Liem generates the take in Suno and reviews it by ear. Only Liem merges.
