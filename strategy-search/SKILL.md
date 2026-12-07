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

Do these in order. Each one ends with a file you can show. If a step cannot be done (no real
trades, a backtester you may not edit), write which step and why, and carry that line in every
report. With a backtester you may not edit, candidates are the settings it already has; list
the ideas it cannot express for the owner.

**If the judge check fails** (it reproduces under about 80% of real fills, or under about 80%
of its fills were real), do not search yet. Fix the backtest if you may. If you may not, state
the correction you will apply to every result (for example, scale fills to the measured fill
rate), label every result "judge fails, corrected by ...", and tell the owner that only a live
run can confirm anything found.

1. **Check the judge.** Replay periods where real trades exist and compare the backtest's
   fills with the real ones: what share of real fills it reproduces, what share of its fills
   were real. With no real trades, or fewer than about 30, report the counts, call the judge
   unchecked in every report, and keep two fill or cost assumptions (a strict one and a
   generous one) beside every result.
2. **Write the target as numbers.** Three to five numbers that describe a working version:
   profit per unit traded, units traded per period, share of positions closed by the planned
   exit, plus anything specific to the strategy (capital in use for a carry trade, queue
   position for a maker). Take them from a real profitable participant if you can measure
   one; otherwise choose the smallest result you would act on and label the numbers as chosen.
   Also write here the **smallest gain worth having** per generation step; scoring uses it.
3. **Write the P&L as an identity.** State the unit and the period (per share per trade, per
   dollar of position per year). Split profit into terms that do not overlap and sum exactly
   to the total. Example for a maker: spread earned on entry − move against us just after the
   fill + drift while waiting to exit + spread on exit + drift on what is held to the end −
   fees. Example for a carry trade: carry earned − entry spread and slippage − exit spread and
   slippage + price move while held − fees − cost of idle capital. Measure every term for the
   baseline. Candidates come from the loss terms, largest first.
4. **List the settings.** Two lists: limits the venue sets (cannot change) and limits we chose
   (can change). Every one of ours is a candidate.
5. **One build, every setting a config key.** A key that is absent means off, or the baseline
   value where a setting cannot be off, and the baseline reproduces its earlier results
   exactly. After this a generation is config files only and should take minutes. Behaviours
   no key can express are collected and added in one later build, not one build per idea.
6. **Split the data.** Lock the most recent 15–20% as the holdout. Cut the rest into at least
   four blocks, each long enough to hold every regime you know of (or say which regime a
   block lacks). The tree file records which blocks each program has run on.

## The loop

**The kept set.** Keep up to 8 programs alive. A program stays if no other program beats it on
every target number from step 2 at once (the target numbers, not the identity terms). So a
program that is worse on money but best on one target number stays: it is a stepping stone, and
the working strategy is often built on one. "Beats" means better by more than that number's
own range; a tie keeps both. Distance from the target is the sum, over the target numbers, of
the shortfall divided by the target. Over 8, drop the one furthest from the target. A
child joins the kept set once it has run on at least two blocks. Record every program in one
tree file: parent, the change, each target number, each term, blocks run on, status.

**The term ledger.** For every kept program, the value of each identity term.

**A generation is 8 children**, each one parent + one change, each with the term it should move
and by how much written down before it runs:

- 4 from the kept program nearest the target, aimed at its worst term (the most negative
  identity term);
- 2 from a different kept program;
- 2 exploration slots: a setting never tried, or a 2×2 probe of two changes to catch changes
  that only work together. The "A and B together" child is the one child allowed two
  changes; pick a pair where at most one has already run alone. A probe uses both slots: one child is "A and B together", the
  other is whichever of A or B has not been run alone; the parent is "neither".

In the first generation only the baseline is kept, so all 8 come from it; aim them at the two
or three largest loss terms, not all at one.

**Scoring.** Compare a child with its parent on the same periods (the difference per period,
paired), on one block first, then a second for those not dropped. Drop a child only when the
upper end of the 95% range of its paired difference is below the smallest gain worth having.
One block never confirms anything. Beside every result state the smallest effect the block
could detect: about 2.8 × (sd of the per-period paired difference) / √n, and with periods that
are correlated in time multiply by √((1+ρ)/(1−ρ)), ρ being the correlation between one period
and the next.

If that detectable effect is larger than the smallest gain worth having, the block cannot
judge the child: run it on more blocks and pool them before dropping or keeping anything.

**The check before any claim.** A "pass" means every item below is done and none contradicts
the claim. A program is not reported as working until all of these are
done on data it was not chosen on:

- the term it was aimed at moved, in the predicted direction;
- it beats a control: the parent with entries removed at random down to the same volume
  (several random draws);
- absolute profit against doing nothing (no positions, capital idle), with a range;
- each month or regime separately;
- the result without its 5 and 20 best periods;
- how much of the profit comes from positions held to the end;
- both fill or cost assumptions, and each latency setting where the backtest has one;
- its trades compared with what real trades in the same state earned, where real trades exist;
- its best, worst and median trade read one by one;
- every signal reads data as it was known at that moment: the received time, not the source's
  own timestamp, and the value published then, not a later revised or final one;
- N, the number of programs tried so far, counting tests made before this search. The best of
  N is biased upward;
- judge coverage: name the kind of order or trade that carries the profit (which fill path,
  which placement, how fast after arrival) and count how many REAL trades of that kind the
  backtest was checked against. A search moves toward wherever the backtest is most generous,
  so the winner usually sits on its least-checked corner. Under about 30 real examples, report
  the result as "not shown to work: unverified against live for its own order type", and
  propose as the next step a minimum-size live run of the strategy itself, replayed on the
  same periods. Define the kind before counting (entry type and the state it trades in) so
  the count cannot be chosen to pass. A live run is real money and needs the owner's go.

**After a pass.** The next generations for that program aim at volume: size, more instruments
or states of the same kind, more price levels. Each again on unseen blocks.

**The holdout.** One look, only when the user says go to the look itself; "find me something
that works" is not that. The programs and the predicted numbers are written to a file before
the look. Nothing is chosen, tuned or re-run from its result.

## Running it

- One agent runs generations back to back and does not stop to ask between them. It waits on
  its own processes; nothing notifies it.
- The lead session reads the tree file and the result files itself between rounds, and steers.
  Working alone, do both: re-read the files before each generation, not your memory of them.
- Give each line of search its own folder and round names so two agents never overwrite each
  other.
- Report after every generation in plain words: result first, a range beside every number,
  what was not checked.
- Stop and say so when five generations add no new member to the kept set.

## What will fool you

- A positive range on the block a program was chosen on. It fails on unseen data most of the
  time.
- A gain that is only less trading. The random-removal control catches it.
- A gain carried by a few periods or by positions held to the end. That is a directional bet.
- A child identical to its parent (the setting never took effect). The predicted-term line
  catches it.
- A gain that sits on a known backtest weakness. Check where the fills came from.
- Blocks that every program has already seen. They choose; only untouched data confirms.
