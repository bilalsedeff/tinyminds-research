# Design and uncertainty

The project wrote its rules for experiments down on 12 November 2026. This page says how the library applies them when it reads older work, much of which was done before.

## What counts as one observation

| What was measured | One observation is | Because |
| --- | --- | --- |
| Needs, survival, trade, anything that passes through shared ground or company | **a world** | Pawns of one world eat from one land and change one another’s day. Nine of them are not nine lives. |
| What one decision brought, where a coin of its own chose the arm | **a decision**, read by pawn as well | The coin makes the arms alike. A pawn’s decisions still resemble each other, so the pooled margin is too narrow. |
| What a method makes of a set of kept moments | **a moment**, or the run where runs differ | The same moments are given to every arm. |
| What happened in one life | **one case** | It shows that something can happen. |

## The same seed is not a pair

Two versions of the program on the same seed begin in the same world. They soon part, because any change in the order of events makes another world. The correlation of two arms on one seed was measured at about 0.1, that is, nearly nothing ([study](../studies/2026-11/reproducibility-and-design.md)). So:

- Intervals here are **unpaired** unless the study measured a correlation that justifies pairing.
- Older studies that paired by seed keep the interval they reported, marked *paired by seed*. The library does not compute them again without the worlds.

## One base, many arms

When several changes are held against the same six base worlds, a base that happened to do well makes every change look bad. It is one finding seen several times. The [study of fresh ground](../studies/2026-12/fresh-ground-and-sowing.md) shows how a loss of ten points became a gain of four on new worlds.

## Trials inside the living world

Trials assign decisions by a coin: thought where it is deserved, thought just below that bar, thought in danger, notes, plans, and in December the pawn’s own tries.

- They are read as many times as anyone likes. So their margins are **anytime-valid** (Robbins’ mixture bound at 95 %, wider than a single look would need), unless the entry names one fixed date for a single reading.
- Readings are cumulative. A reading of December holds that of November. They are never added.
- An arm can reach the next decision of the same pawn. Such spillover would make the arms more alike, not less.

## What was decided beforehand

A **primary** measure and its rule were written before the first run. Everything else is secondary. A reading that nobody had planned is marked *after the fact*. With thirty intervals at 95 %, one or two miss nought by chance alone, and the pages that show many intervals say so.

## What the library does not do

It pools no studies. The worlds, the laws, the models and the reward changed between nearly any two of them. A row of effects from different months is a table and never an average.
