---
title: "Critic rubric v0.2"
date: 2026-12-30
tags:
  - ar-ti-fi-cial
  - decision
---

# Critic rubric v0.2

- **Date:** 2026-12-30
- **Decided by:** Liem Ho
- **Touches taste.md:** no

Liem settled the open questions on the Critic rubric. The persona backstory is also settled: he approved `band/persona.md` as is.

## 1. Pass threshold

- **Choice:** Start at `pass_threshold` `3.50`, with no criterion below 3 and no hard-fail gates. After Liem independently grades the Critic's first 10 reviews in `metrics/`, raise `pass_threshold` to `3.80`. During calibration the REVISE band is `2.80–3.49`.
- **Why:** The first reviews need a reachable bar while Liem checks whether the Critic's scores match his ear. A single named value keeps the later raise easy to make in one place.

## 2. Copyright tracking

- **Choice:** Every lyric version records `human_lyric_contribution`: which lines Liem wrote or edited by hand, by line number and/or text, plus a short note.
- **Why:** The ground rules ask for human-written lyric input where possible. A line-level record keeps that contribution visible on the lyric, the handoff, and the pull request.

## 3. Audio review input

- **Choice:** The Critic judges takes in two ways. An audio-capable model listens. The Arranger attaches a transcript plus artifact notes (looped sections, rushed or garbled words, metallic or robotic artifacts, timing issues). Comparing the transcript to the approved lyric will be a GitHub Action later.
- **Why:** Listening catches vocal and mix problems. A transcript makes swallowed or invented words checkable, including by a later deterministic Action.

## Notes

Rubric bumped to v0.2. Details live in `members/critic-rubric.md`.
