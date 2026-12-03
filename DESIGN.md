# Design — Seven-Day Desk-Break Plan

## What the judge rewards, in its own order

The brief weighs five things, most important first: (1) a day-by-day
seven-day plan, one routine per day of five minutes or less, no
equipment, with stretches, eye rest, posture work and a breathing
reset; (2) every movement safe for an ordinary office worker; (3) each
day specific — exact moves, hold/repeat counts, time of day; (4) a
beginner can follow it cold; (5) it genuinely eases desk strain.

## How this entry answers each one

1. **Completeness.** All seven days are present, one routine each, and
   all four required elements are in the week: stretches (neck,
   shoulders, back, hands, legs), eye rest (Tue/Thu/Sat), posture work
   (chin tucks, sit tall, chest opener), and a breathing reset every
   single day — so no day is missing an element the brief asks for.
2. **Safety.** Seated or desk-supported moves only, done slowly and
   gently. No backbends, no neck cracking, no inversions, no "push
   through the pain". Standing moves (calf raises, marching) say to
   hold the desk. The header line tells the reader to stop if anything
   hurts.
3. **Specificity.** Every day carries a clock time and counts: "chin
   tucks, hold 5s x10", "look 20 ft away for 20s, 3 times", "box
   breathing 4-4-4-4, 4 rounds". Nothing says just "stretch".
4. **Beginner-followable.** Counts are spelled out in words ("3 times",
   "4 rounds") instead of bare abbreviations, and each day is one
   line the reader follows top to bottom.
5. **Real desk strain.** Each body part a desk day punishes gets its
   own day — neck/shoulders Mon, eyes Tue, back/posture Wed,
   hands/wrists Thu, legs Fri — then a full reset Sat and a slow
   wind-down Sun.

## Why this shape

Two candidate plans were drafted and tournamented pairwise under the
published criteria in strict order. Both were complete and safe; the
winner was picked because it spells its counts out in words, which
wins criteria 3 and 4 outright, while tying the rest. The loser was a
tighter version using abbreviations ("10x5s", "20s x3", "x4") — same
moves, harder to follow cold.

## Safety audit of every movement

- Slow neck rolls, shoulder rolls, chin tucks: gentle, seated, no load.
- 20 ft gaze + slow blinks: eye rest, no movement at all.
- Box breathing (4-4-4-4) and slow breaths: standard calm-breathing
  counts, no strain.
- Seated spinal twist, chest opener, sit tall: seated, held gently.
- Wrist circles, finger spreads: small joints, no load.
- Calf raises holding the desk, ankle circles, marching in place:
  standing but supported, low impact.

## Program

`main.py` holds the plan as one fixed string and writes it to
`/output/entry.txt`. It asserts the 1–1000 character gate and UTF-8
before writing. It reads nothing from outside the repository, takes no
input, and is deterministic: every run writes byte-identical output.
