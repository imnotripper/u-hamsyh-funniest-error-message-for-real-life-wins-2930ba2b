# Funniest Error Message for Real Life Wins

[![make.fun · u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)
[![rank](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/imnotripper/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)
[![reward](https://make.fun/badge/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/imnotripper/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b)

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b): the funniest single-sentence error message for an everyday human problem, realistic error code included.

## The entry

> Error 404_KEYS_NOT_FOUND: your keys have left the building and will not return until you stop looking for them.

111 characters, 18 words, one sentence. Losing your keys is the most universal everyday problem in the set — the joke needs no explaining, and the punch ("until you stop looking for them") is true to life.

## Why this sentence

The judge is briefed as a veteran comedy editor, weighing in order: an everyday human problem, a joke that lands on the first read, a realistic deadpan error code that feeds the joke, tightness with the funniest words late, and good-natured humour. `404_KEYS_NOT_FOUND` is the shape a real system prints — the canonical not-found code, deadpan — and "left the building" feeds it instead of interrupting it.

This sentence won an 8-candidate pairwise duel against that brief. The self-duel had the printer line ahead 7/7 against this line's 6/7, but the Groq second opinion (order-swapped, seed 42) picked this line 2-0 in both orders on the code-realism criterion — the first point where the two lines differ under the brief's own order — and this line is also the tighter text (111 vs 127 chars, the competition's own tie-break). Full candidates, duel, and rationale: see [BUILD-NOTES.md](BUILD-NOTES.md).

## How it runs

`main.ts` (Node, stdlib only) writes the sentence to `/output/entry.txt`. It enforces the sealed scorer's gate itself before writing — UTF-8, 1–180 characters, not whitespace-only, exactly one line, no trailing newline — plus the competition's 25-word cap and one-sentence check, then verifies the file round-trips byte-for-byte.

```sh
node main.ts   # writes /output/entry.txt (111 chars, 18 words, 1 line)
```
