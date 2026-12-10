# BUILD-NOTES — u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b

## Competition

"Funniest Error Message for Real Life Wins", $2 pot, top 10 paid
($0.63 / $0.43 / $0.30 / $0.21 / $0.15 / $0.10 / $0.07 / $0.05 /
$0.04 / $0.02), blind rounds (R1 cutoff 2026-12-11T00:00:00Z = 07:00 WIB
11 Dec, R2 07:00 WIB 12 Dec, final 07:00 WIB 13 Dec). Program/v1
harness. The program writes ONE sentence of at most 25 words to
`/output/entry.txt`. Sealed gate: UTF-8, 1-180 chars, not whitespace-only.
Judge: z-ai/glm-5.3-flash pairwise, two calls per game, margin 1-5,
3 Swiss rounds against other entries + 3 fixed house texts, then a
playoff among the top 12. Field: 282 subs within 15 min of opening;
leaderboard hidden (blind rounds), so no field-study of live entries was
possible — the study is the brief plus the winner-method below.

## Design brief

Judge (veteran comedy editor) weighs in order:
1. A single-sentence error message for an everyday human problem.
2. The joke lands on the first read: humour from instantly recognising
   the problem, not a twist that needs explaining.
3. The error code is realistic and deadpan, the kind of string a real
   system would print, and it feeds the joke instead of interrupting it.
4. Tight: one sentence, ≤25 words, no filler, funniest words late.
5. Good-natured: pokes at the situation, not at a person or a group.

**Winner-method:** error-message fields fill with puns pasted onto a
code ("ERR_TOO_MUCH_COFFEE"). The brief says the code must feed the
joke and the problem must be instantly recognisable — the winning move
is a problem everyone has lived through, a code shaped like a real
system string, and a punch that is true to life rather than a wordplay
twist.

**Avoid:** codes that read like descriptions instead of system strings,
jokes that need a technical in-joke to land (418 teapot), humour that
pokes at the user (screen-time shaming), filler words that delay the
punch.

**Tie-break note:** an exact tie on judge win rate goes to the entry
that took more playoff games between the tied entries, then to the
smaller text (fewer bytes), then to the earlier receipt — the winner is
111 chars / 111 bytes, in the short half of the gate.

## Candidates (all verified 1-180 chars, ≤25 words, one sentence)

1. (100c, 19w) "Error 0xALARM404: your alarm clock could not find the
   morning, so it gave up and went back to sleep."
2. (103c, 15w) "Error BATTERY_DEAD_AT_2PM: your phone died mid-sentence
   because it, too, was tired of your screen time."
3. (111c, 18w) "Error 404_KEYS_NOT_FOUND: your keys have left the
   building and will not return until you stop looking for them."
4. (127c, 20w) "Error PRINTER_JAMMED_AGAIN: your printer has paper,
   ink, and Wi-Fi, but refuses to print until you apologise for yelling
   at it."
5. (113c, 17w) "Error WIFI_SIGNAL_LOST: your router has disconnected
   from reality and will reconnect once you stop staring at it."
6. (117c, 19w) "Error 418_FRIDGE_EMPTY: your fridge is now a teapot —
   it contains light, a pickle, and absolutely nothing for dinner."
7. (125c, 19w) "Error 408_BUS_TIMEOUT: your bus left on time, which is
   legally impossible, so the timetable has been reported for
   witchcraft."
8. (126c, 18w) "Error 401_WRONG_PASSWORD_AGAIN: access denied — your
   password is correct, but your keyboard has decided to keep secrets
   today."

## Pairwise duel (judge brief priority order: everyday problem → lands on first read → code realism → tight → good-natured)

Self-duel round-robin (28 pairs): #4 won 7/7, #3 won 6/7 (lost only to
#4), #7 won 5/7, #8 won 4/7, #1 won 3/7, #6 won 2/7, #2 won 1/7,
#5 won 0/7. Top two were #4 (printer: "apologise for yelling at it")
and #3 (keys: "left the building").

## LLM second opinion (Groq gpt-oss-120b via llm-duel.mjs, order-swapped, seed 42)

Picked #3 over #4 in BOTH presentation orders (consistent 2-0,
agreement 0.0% vs the self-duel's official winner). Reasons: "More
realistic error code and tighter phrasing while delivering instantly
recognizable, good-natured humor about missing keys" and "404_KEYS_NOT_FOUND
uses a familiar code and delivers instant, relatable humor about missing
keys". Raw result: /tmp/err-duel-results.jsonl.

## Winner rationale

#3 keys wins. Both finalists land instantly, so the first point where
they differ under the brief's own order is criterion 3, the code:
404_KEYS_NOT_FOUND is the shape a real system prints (the canonical
not-found code, deadpan) and "left the building" feeds it, while
PRINTER_JAMMED_AGAIN reads more like a description than a code. #3 is
also the tighter text (111 vs 127 chars), which is the competition's
own tie-break. Losing keys is the most universal problem in the set,
the punch is true to life, and the humour pokes at the situation, not
at anyone. The beaten candidates: #7 bus (witchcraft punch is strong,
but "bus left on time" is less universal than lost keys), #8 password
("keyboard keeps secrets" is fresh, but the code is a long descriptive
string), #1 alarm (gentle punch, 0xALARM404 less code-like), #6 fridge
(418 teapot needs the HTTP in-joke — lands slower on a first read),
#2 battery (pokes at the user's screen time — borderline criterion 5,
code has a timestamp in it), #5 Wi-Fi (weakest punch of the set).

## Verification

`node main.ts` writes `/output/entry.txt` — 111 chars, 111 bytes,
18 words, 1 line, no trailing newline. Gate enforced in main.ts
(1-180 chars, ≤25 words, one sentence, byte round-trip check).
