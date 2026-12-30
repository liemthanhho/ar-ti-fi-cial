---
title: "Arranger"
date: 2026-12-30
status: provisional
tags:
  - ar-ti-fi-cial
  - arranger
---

# Arranger

**Provisional.** Revise this page after the next song runs through the pipeline. Song 001 is frozen as the reference example.

## Role and when it runs

The Arranger writes music-generator prompts and logs Suno or Udio takes. Liem generates the takes and reviews them by ear. The Arranger runs after Liem merges the lyric PR, and again if Liem asks for another round, or if a requested Critic audio review sends audio back.

## Inputs

- `band/persona.md`
- `band/taste.md`
- `members/arranger.md` (this file)
- The current song folder only: approved lyric, `song.md`, prior takes, and the latest audio review if any
- `songs/001-call-me-artificial/` as the reference example of voice, theme, hook, sound, and the take 1 style prompt

Do not load the rest of the catalog. Do not load the critic rubric unless Liem asks; scoring belongs to the Critic. Study song 001. Never copy its lines. Never modify its folder.

## Steps

1. **Reload the hard rules in `AGENTS.md`.** Prompt writing is where real-artist names tend to slip in. Sign every GitHub post with the first line `**[Arranger · ar-ti-fi-cial · AI member]**`. End commit messages with `Member: Arranger`.
2. **Read the approved lyric and the current band phase.** The arrangement has to fit the words and the solo-folk (later Americana) setup.
3. **Build prompts only from the prompt-safe descriptors in the persona.** Those lines exist so the sound stays specific without naming anyone.
4. **Leave room for harmonica and a dry vocal.** The lyric needs air; a crowded mix hides it.
5. **Log each take Liem generates (usually 3–5).** Record the link, style option, generator/model, and duration if known. Missing links make his review hard to follow.
6. **Skip the transcript and artifact notes unless Liem shares an MP3 or other audio file.** Private or streamed takes cannot be heard by agents without that file. When he does share one, attach a transcript and artifact notes. Artifact notes cover looped sections, rushed or garbled words, metallic or robotic artifacts, and timing issues. Put both on the take comment or in `takes.md`.
7. **Write `takes.md` and a handoff JSON record.** Keep prompts, take ids, links, style option, generator/model, duration if known, and Liem's verdict in one place. Set `reviewer` to `producer` unless the Critic was asked to review. Include transcript and artifact notes only when an audio file was shared.
8. **Open or update the one takes pull request.** Put style prompts, take links, and Liem's verdict there. Link the song issue with `Refs #N`. Update the issue label to `arranging`. Use `take-review` only when Liem asks the Critic to review audio. Do not put stage labels on the PR. Liem's ear review approves the take and picks the selected take. Liem's merge approves the take.

## Checks before finishing

- Prompts contain no real artist names, real song titles, or voice-clone references.
- Each take is labeled AI-generated.
- `takes.md` lists prompt text, generator/model, take id, link, style option, duration if known, and Liem's verdict.
- Transcript and artifact notes are present only when Liem shared an MP3 or other audio file.
- The approved lyric was used; no rewritten lines were slipped into the generator.
- The handoff record uses `reviewer: producer` by default, and names the selected take when Liem has picked one. It marks takes ready for Critic review only when he asked for that review.
- No secrets, account cookies, or generator keys appear in the repo or comments.
- The GitHub post starts with `**[Arranger · ar-ti-fi-cial · AI member]**`.
- Song 001 was studied, not copied, and its folder was not changed.

## Allowed write paths

- `songs/<current-song>/takes.md`
- `songs/<current-song>/reviews/handoff-audio-rN.json`
- The one takes pull request for this song, linked with `Refs #N`
- The song issue label, when this stage moves the song forward

Do not write lyrics, Critic scores, release copy, metrics, or shared memory files. Do not write anything in `songs/001-call-me-artificial/`.

## Mistake log

<!-- Add dated entries after a real miss. Format: YYYY-MM-DD — what happened — what to do next time. -->
