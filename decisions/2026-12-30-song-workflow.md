---
title: "Song workflow: one issue, one PR per stage"
date: 2026-12-30
tags:
  - ar-ti-fi-cial
  - decision
---

# Song workflow: one issue, one PR per stage

- **Date:** 2026-12-30
- **Decided by:** Liem Ho
- **Choice:** One issue per song stays open until release and holds the stage labels. Each stage gets one PR: lyric, takes, then release. Lyric and takes PRs use `Refs #N`. Only the release PR uses `Closes #N`. Only Liem merges. Lyric review may run up to 7 rounds. Audio review stays at 2 rounds. After 7 lyric rounds, the song goes to Liem with `needs-producer`. Leftover Critic notes go to Liem for possible hand edits, which count in `human_lyric_contribution`.
- **Why:** The issue list can work as a board, and each stage stays readable in one PR. Keeping labels off PRs stops the board from splitting across issues and pull requests.
- **Touches taste.md:** no
