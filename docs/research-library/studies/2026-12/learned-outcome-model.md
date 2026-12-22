# A first model of outcomes, learned from a pawn’s own record

*Can a pawn’s own past acts foretell, with calibrated chances, what the next will come to?*

**In short.** A pawn’s own past acts foretell what its next chosen act will come to. Over the same later acts, cells that went on learning were surprised by 0.198 bits an act, and the same cells frozen five days before by 1.273. It is the project’s first comparison of learning with a frozen self.

|  |  |
| --- | --- |
| Evidence | **Working** · ▲ benefit |
| Obtained by | Replay on records |
| Standing today | In the living world |
| Period | 2026-12-06 to 2026-12-22 |
| World | The living world. First a replay of its kept acts, since 8 December cells kept as each pawn lives. |
| Minds | None. Counts with a simple backoff. |
| Numbers | Checked against the project’s own record |
| Topics | [Imagination and learned predictions](../../topics/mental-simulation.md) · [Sleep, reflection and self-revision](../../topics/sleep-and-self-revision.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/outcome-cells.dark.svg">
  <img alt="Left, horizontal bars of surprise in bits per act: 2.81 for the base rate, 0.79 for the act and tool, 0.58 with the kind of thing, 0.55 with the memory of the thing, 0.36 with the parts of untried acts. Right, a calibration plot of six bands of stated chance against the share that came; the lowest and highest bands lie on the diagonal and the middle ones below it: 0.79 stated, 0.64 came." src="../../figures/outcome-cells.light.svg" width="720">
</picture>

**Reading.** The more precisely a prediction keeps the act, the thing and what that thing last gave, the fewer surprises are left. In the living world chances near nought and near one came true as stated, while those in between were set too high.

**Limit.** Most acts are repeats of acts already known, which makes them easy. These cells are the observer’s: no pawn reads them or decides by them, so nothing here is a benefit to a pawn.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/learning-on-or-frozen.dark.svg">
  <img alt="Horizontal bars of bits an act: 1.27 for cells frozen on 10 December, 1.24 on 11 December, 0.39 on 13 December, 0.26 on 15 December, and 0.20 for cells that learned on." src="../../figures/learning-on-or-frozen.light.svg" width="720">
</picture>

**Reading.** Over the same later acts, cells that kept learning were surprised by 0.20 bits an act and cells frozen five days earlier by 1.27. Most of that gap had closed in cells frozen two days before.

**Limit.** What was frozen is an observer’s model, not a pawn. The comparison shows that recent experience carries information about later acts, not that any behaviour improved. The error at acts the frozen cells had never met does most of the work.

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | Each finer level of memory lowers the surprise. |
| Unit of analysis | act of the hands |
| Independent units | 9 pawns |
| Arms | base rate · A: the act · B: and the kind of thing · C: and what that thing last gave · C over parts |
| Window | each act foretold from the acts before it alone |
| Rule or primary measure | Surprise in bits and Brier score. |

## What was measured

| Measure | Value | Against | Unit | n | Role |
| --- | --- | --- | --- | --- | --- |
| [Surprise by the base rate](../../measures.md#surprise-bits) | 2.806 |  | bits an act |  | Descriptive |
| [Surprise by the act and the kind of thing (B)](../../measures.md#surprise-bits) | 0.579 |  | bits an act |  | Primary |
| [Surprise with the parts of untried acts (C over parts)](../../measures.md#surprise-bits) | 0.360 |  | bits an act |  | Primary |
| [Cells frozen five days before the acts foretold](../../measures.md#surprise-bits) | 1.273 | 0.198 | bits an act |  | Primary |
| [Cells that went on learning](../../measures.md#surprise-bits) | 0.198 |  | bits an act |  | Primary |
| [Living world: stated chance 0.79, share that came](../../measures.md#calibration) | 0.635 | 0.792 | share | 636 forecasts | Secondary |

## What it does not show

- It is the observer’s model. No pawn reads it or decides by it, so no benefit to a pawn follows.
- Bits of surprise are a loss, and their ratio is no ratio of accuracy. By the Brier score the same two stand at 0.033 and 0.084.
- It is another thing than showing System 2 its pawn’s earlier results in words, which was tried by a coin of its own.
- Most acts repeat known ones. The frozen cells fail mostly at acts they had never met.
- Chances between one and nine in ten are stated too high: of those stated at 0.79, 0.64 came.

## What came of it

The cells are kept for the observer. Using them in a decision waits for its own word.

## Related

- [Can a condition be learned from a pawn’s own record?](./a-condition-from-evidence.md)
- [Imagination held against the world](./foresight-of-the-hands.md)
- [How expectation and reward change with age](./learning-curves.md)
- [Telling System 2 what its pawn’s own tries came to](./own-tries.md)

## Source

The project’s own research record of 22 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
