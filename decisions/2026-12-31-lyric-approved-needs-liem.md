---
title: "lyric-approved needs Liem's approval"
date: 2026-12-31
tags:
  - ar-ti-fi-cial
  - decision
---

# lyric-approved needs Liem's approval

- **Date:** 2026-12-31
- **Decided by:** Liem Ho (proposed by the Songwriter, an AI member; takes effect when Liem merges this PR)
- **Choice:** `lyric-approved` goes on the song issue only after Liem approves a final lyric in his own words: a message or comment naming the final version, or his merge of the lyric PR. The Songwriter sets it then and links his approval in the PR. A Critic PASS never sets it. The Songwriter sets `lyric-draft` when it opens the lyric PR and `lyric-review` when it sends v1 to the Critic. The issue stays at `lyric-review` through every Critic round, PASS or REVISE.
- **What lost, and why:** The old rule let the Critic set `lyric-review` or `lyric-approved` after each review. On song 003 (issue #12), the Critic set `lyric-approved` after its round 1 PASS, 14 seconds after `lyric-draft` went on. That skipped `lyric-review` and showed the lyric as approved while Liem was still asking for rounds 2 to 5. The same happened on song 002 (issue #5) after round 1. All bots post through Liem's account, so the label history cannot show which member changed a label.
- **Touches taste.md:** no

## Notes

Files changed: `AGENTS.md` (issue, PR, and label flow), `members/songwriter.md` step 8, `members/critic.md` step 9, `.github/labels.yml` descriptions for `lyric-review` and `lyric-approved`, and `decisions/README.md`.
