# Schemas

- [`handoff.schema.json`](handoff.schema.json) — every pipeline handoff. Arranger audio handoffs set `reviewer` to `producer` by default. Take `transcript` and `artifact_notes` are optional unless Liem shared an audio file.
- [`handoff.example.json`](handoff.example.json) — example Songwriter handoff, including `human_lyric_contribution`
- [`critic-review.schema.json`](critic-review.schema.json) — Critic review JSON from `members/critic-rubric.md`. Audio reviews are written only when Liem provides a file or asks. `transcript` and `artifact_notes` may be null. Reviews include `emotional_impact` in `scores` and `hardest_hitting_line` (2027-01-01).
- [`critic-review.example.json`](critic-review.example.json) — the rubric's lyrics example

GitHub Actions that validate these files come later. Until then, agents still write records in this shape.
