---
name: strategy-search
description: >-
  Use when asked to find, improve or optimise a trading strategy (or any rule set scored by a
  backtest or simulator) by search — "find a strategy that works", "optimise this", "keep
  searching", "run generations", "evolutionary", "why does nothing we test work", or after
  several single-change tests have all come back flat. Sets up a loop that stacks changes, keeps
  a set of partial winners, tracks each profit-and-loss term separately, and checks every result
  on unseen data before it is believed. NOT for testing one named idea once, explaining one
  loss, or a plain parameter sweep.
---

# strategy-search

A search loop for strategies scored by a backtest. Use it when one-change-at-a-time testing has
stopped finding anything.

## Why plain testing finds nothing

Each of these happened in the search this skill came from. Check your current loop for all five
before you start.

1. **Nothing accumulates.** Every candidate is baseline + one change, compared with the
   baseline. A strategy that needs four changes together is never built, because three of the
   four are flat or negative alone and get dropped.
2. **One noisy score.** Net profit per period is noisy and goes up when the strategy simply
   trades less. A change that fixes one loss and worsens another scores as nothing.
3. **The judge is wrong.** If the backtest fills or prices differently from the real venue, the
   search optimises the error.
4. **Candidates are guesses.** Ideas about the strategy, with no measurement showing where the
   money is lost.
5. **Slow and narrow.** A code build per candidate, and a handful of idea families.

## Before the first generation

Do these in order. Each one ends with a file you can show.

1. **Check the judge.** Replay periods where real trades exist and compare the backtest's
   fills with the real ones: what share of real fills it reproduces, what share of its fills
   were real. If no real trades exist, say so in every report and keep two fill assumptions
   (a strict one and a generous one) beside every result.
2. **Write the target as numbers.** What a working version looks like: profit per unit traded,
   units traded per period, share of positions closed as planned. Take them from a real
   profitable participant if you can measure one.
3. **Write the P&L as an identity.** Split profit per unit into terms that sum exactly to the
   total. Example for a maker: spread earned on entry − move against us just after the fill +
   drift while waiting to exit + spread on exit + drift on what is held to the end − fees.
   Example for a carry trade: carry earned − entry cost − exit cost + price move while held −
   fees − cost of idle capital. Measure every term for the baseline. The largest loss terms are
   where candidates come from.
4. **List the settings.** Two lists: limits the venue sets (cannot change) and limits we chose
   (can change). Every one of ours is a candidate.
5. **One build, every setting a config key.** A key that is absent means off, and the baseline
   reproduces its earlier results exactly. After this a generation is config files only and
   should take minutes. Behaviours no key can express are collected and added in one later
   build, not one build per idea.
6. **Split the data.** A search set, cut into blocks, and a locked holdout of the most recent
   data. Write down which blocks each program has been run on.

## The loop

**The kept set.** Keep up to 8 programs alive. A program stays if no other program beats it on
every target number at once. So a program that is worse on money but best on one term stays: it
is a stepping stone, and the working strategy is often built on one. Record every program in
one tree file: parent, the change, each term, status.

**The term ledger.** For every kept program, the value of each identity term.

**A generation is 8 children**, each one parent + one change, each with the term it should move
and by how much written down before it runs:

- 4 from the kept program nearest the target, aimed at its worst term;
- 2 from a different kept program;
- 2 exploration slots: a setting never tried, or a 2×2 probe of two changes (neither, A, B,
  both) to catch changes that only work together.

**Scoring.** Compare a child with its parent on the same periods (paired difference), small
blocks first. Drop a child only when its best plausible case is still below the smallest gain
worth having. Never promote on a small block. State the smallest effect the block can detect
beside every result.

**The check before any claim.** A program is not reported as working until all of these are
done on data it was not chosen on:

- the term it was aimed at moved, in the predicted direction;
- it beats a control that removes trades at random down to the same volume;
- absolute profit against a do-nothing arm, with a range;
- each month or regime separately;
- the result without its 5 and 20 best periods;
- how much of the profit comes from positions held to the end;
- both fill assumptions, and each latency or cost setting;
- its trades compared with what real trades in the same state earned;
- its best, worst and median trade read one by one;
- every signal reads data as it was received, not the source's own timestamp;
- N, the number of programs tried so far. The best of N is biased upward.

**After a pass.** The next generations for that program aim at volume: size, more states of
the same kind, more price levels. Each again on unseen blocks.

**The holdout.** One look, only when the user says go. The programs and the predicted numbers
are written to a file before the look. Nothing is chosen, tuned or re-run from its result.

## Running it

- One agent runs generations back to back and does not stop to ask between them. It waits on
  its own processes; nothing notifies it.
- The lead session reads the tree file and the result files itself between rounds, and steers.
- Give each line of search its own folder and round names so two agents never overwrite each
  other.
- Report in plain words: result first, a range beside every number, what was not checked.
- Stop and say so when five generations leave the kept set unchanged.

## What will fool you

- A positive range on the block a program was chosen on. It fails on unseen data most of the
  time.
- A gain that is only less trading. The random-removal control catches it.
- A gain carried by a few periods or by positions held to the end. That is a directional bet.
- A child identical to its parent (the setting never took effect). The predicted-term line
  catches it.
- A gain that sits on a known backtest weakness. Check where the fills came from.
- Blocks that every program has already seen. They choose; only untouched data confirms.
