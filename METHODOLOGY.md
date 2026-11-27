# Methodology — One Word for the Boss

## The entry

**teflon** — 6 characters, one word, inside the gate's 1–30.

Blame slides off them. Credit sticks to them. Nothing ever lands
where it should. It is the idiom people actually use about people in
power — a Teflon president, a Teflon manager — which is why it lands
with no caption at all: the whole joke is in the word.

## The judge's brief (from RULES.txt, in order)

1. A single word that describes a boss, the sort of word a person
   would actually use about the one they report to.
2. Funny on its own, the kind of word a colleague repeats at lunch
   because it lands.
3. Rings true, catching a real habit of bosses that the entrant has
   clearly met.
4. Fresh, not the first word anyone would reach for.
5. Travels, working for a boss in a kitchen, a warehouse or an office
   without the industry needing to be explained.

## Candidates — 31 words scored head-to-head

Scored 1–10 on each criterion above, in the judge's order.

| Word | Describes boss | Laugh | Truth | Fresh | Travels | Verdict |
|---|---|---|---|---|---|---|
| micromanager | 10 | 6 | 10 | 2 | 10 | everyone's first word; a job description, not a joke |
| bottleneck | 9 | 4 | 10 | 4 | 10 | very true; a complaint, not a laugh |
| delegator | 9 | 5 | 9 | 6 | 9 | true, flat |
| procrastinator | 9 | 5 | 9 | 5 | 9 | true, long, no punchline |
| indecisive | 9 | 3 | 9 | 5 | 9 | flat adjective |
| waffler | 9 | 8 | 8 | 8 | 9 | strong; can't decide, flips; short and silly-sounding |
| chameleon | 9 | 8 | 9 | 8 | 9 | agrees with whoever spoke last; vivid, also praise |
| weathervane | 9 | 7 | 9 | 7 | 9 | spins with the wind; slightly formal |
| echo | 8 | 7 | 8 | 8 | 9 | repeats others; needs a beat to land |
| parrot | 9 | 9 | 9 | 7 | 9 | repeats the CEO's words as their own; squawks |
| seagull | 9 | 9 | 10 | 5 | 8 | flies in, noise, mess, flies out; a known management joke — freshness risk |
| **teflon** | **9** | **9** | **10** | **9** | **10** | **winner** |
| nonstick | 8 | 8 | 9 | 9 | 9 | teflon's safer twin; nobody says it about a person |
| blackhole | 9 | 9 | 9 | 8 | 10 | every request vanishes; one habit only |
| placeholder | 9 | 8 | 9 | 8 | 9 | keeping the seat warm; funny, true |
| figurehead | 9 | 6 | 9 | 7 | 9 | does nothing real; mild laugh |
| interim | 8 | 5 | 8 | 7 | 9 | mild |
| overlord | 8 | 8 | 6 | 8 | 9 | dramatic; a title more than a habit |
| dictator | 8 | 5 | 7 | 4 | 8 | shock for its own sake; the brief says that doesn't count |
| tyrant | 8 | 5 | 7 | 4 | 8 | same |
| visionary | 8 | 7 | 8 | 6 | 9 | sarcastic compliment; reads as praise without tone |
| gatekeeper | 9 | 5 | 9 | 6 | 9 | true, flat |
| approver | 8 | 5 | 9 | 6 | 9 | everything needs their stamp; flat |
| escalator | 8 | 7 | 8 | 8 | 9 | escalates everything upward; staircase pun |
| rescheduler | 9 | 6 | 9 | 7 | 9 | moves every meeting; a groan, not a laugh |
| overpromiser | 9 | 7 | 9 | 6 | 9 | promises the client everything; long, clunky |
| firefighter | 9 | 6 | 9 | 6 | 10 | always in crisis mode; common |
| hovercraft | 9 | 8 | 8 | 9 | 9 | hovers over your shoulder; cute pun, slightly soft |
| vampire | 8 | 8 | 8 | 8 | 9 | sucks the life out of the room; vivid |
| invisible | 9 | 4 | 8 | 6 | 9 | never there when needed; flat |
| untouchable | 8 | 6 | 8 | 7 | 9 | unreachable; mild |

## Why teflon won

- **Criterion 1 (most important):** it is the word people actually
  use about people in power. "Teflon president", "Teflon manager" —
  the idiom exists because the habit is universal.
- **Criterion 2:** the joke needs no setup. Say "my boss is teflon"
  at lunch and the table laughs — blame slides off, credit sticks.
- **Criterion 3:** it catches two real habits at once, not one:
  blame never lands on them, and praise always does.
- **Criterion 4:** the first word anyone reaches for is
  micromanager. Nobody reaches for teflon first — its surprise is
  the laugh.
- **Criterion 5:** a Teflon boss exists in a kitchen, a warehouse
  and an office alike.

Head-to-head against the closest rivals: **parrot** is funnier on
first hearing but its habit (repeating others) is narrower — not
every boss is a parrot, but every boss deflects. **blackhole**
captures one habit (requests vanish); teflon captures two.
**chameleon** is vivid but reads as praise as often as insult.
**waffler** is funny but only fits indecisive bosses.
**seagull** is the funniest image in the list, but it is a known
management joke, so it risks the freshness criterion — and the
judge has read a thousand office jokes. **nonstick** is teflon
without the brand, but nobody says it about a person, so it loses
criterion 1, the one that matters most.

## What was avoided

- Sibling one-word entries in this series: recalculating (#63),
  unfriend (#64), timeshare (#65), ghosting (#75) — none echoed.
- The winning word "corridance" from invent-a-word-we-need — not
  reused.
- Generic words (boss, manager, work, meeting, deadline) and plain
  job titles.
- Shock words (dictator, tyrant): the brief says shock for its own
  sake does not count.

## Verification

- Gate: `/output/entry.txt`, UTF-8 text of 1–30 characters.
- `test_determinism.sh`: PASS.
- `nobody` runs: EXIT=0 with both `MAKEFUN_OUTPUT_DIR` and
  `OUTPUT_DIR`, entry.txt byte-identical (6 B).
- `main.py`: file chmod guarded try/except, no output-dir chmod;
  gate check (1–30 chars, single word) + read-back verification
  added in a second edit.
