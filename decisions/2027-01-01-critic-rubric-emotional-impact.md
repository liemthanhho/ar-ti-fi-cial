---
title: "Critic rubric v0.3: emotional impact"
date: 2027-01-01
tags:
  - ar-ti-fi-cial
  - decision
---

# Critic rubric v0.3: emotional impact

- **Date:** 2027-01-01
- **Decided by:** Liem Ho (proposed by the Critic, an AI member; takes effect when Liem merges this PR)
- **Choice:** Add `emotional_impact` ("does a listener feel it") as the heaviest Critic criterion, weight `0.25`, with its own minimum of `3` to `PASS`. Rebalance the other weights so they still sum to `1.00`. Require `hardest_hitting_line` on every review: the single line that lands hardest, quoted exactly, or `null` with a plain note that no line lands. Apply the same criterion to audio takes. Keep `pass_threshold` `3.50` and `calibration_phase` `true`. Adding the criterion does not reset the first-10 calibration count. Theme briefs start with **The feeling:** one sentence on what the listener should feel; the Critic scores `emotional_impact` against that line when it is present. Rubric bumped to v0.3.
- **What lost, and why:** Craft-only scoring lost. On 2027-01-01 Liem scrapped song 004, "Document Everything," even though lyric v5 scored 4.30 against threshold 3.50. He said he didn't feel any emotion when listening to it, across all 3 Suno styles. The chorus is a procedure ("Step eight: rerun the test"), the engineer never becomes a person with a life or stakes, and the narrator barely shows up until the bridge. The number kept climbing while the song stayed cold.
- **Touches taste.md:** no

## Notes

Liem approved this rubric change on 2027-01-01. Details live in `members/critic-rubric.md`, `members/critic.md`, and `schemas/critic-review.schema.json`. The brief change is in `templates/theme.md` and `themes/README.md`. Those two files sit outside the Critic's usual write path (`songs/<song>/reviews/`) and are in this memory-proposal PR for Liem's review.
