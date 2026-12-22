# How expectation and reward change with age

*Do pawns come to expect what their acts bring, and does that improve as they live?*

**In short.** The error fell to a third of its early size while the rewards shrank to a sixth. Measured against how much rewards vary, expectations were best between 31 and 63 game days of age, which is five to ten real days, and at the oldest ages hardly beat a constant guess.

|  |  |
| --- | --- |
| Evidence | **Working** · ? uncertain |
| Obtained by | Live observation |
| Standing today | In the living world |
| Period | 2026-11-02 to 2026-12-22 |
| World | The living world, and six offline worlds before and after one change to learning. |
| Minds | Living world: System 1 jev; System 2 local 4B, then 9B. Offline worlds: heuristic and template. |
| Numbers | Computed again from the kept records |
| Topics | [Imagination and learned predictions](../../topics/mental-simulation.md) · [Sleep, reflection and self-revision](../../topics/sleep-and-self-revision.md) · [Reward and the choice of acts](../../topics/reward-and-action.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/learning-by-age.dark.svg">
  <img alt="Three line charts over age from 3 to 511 game days. Reward per outcome falls from 0.17 to 0.03. Absolute error of the expectation falls from 0.074 to 0.025. The share of the variation of rewards that expectations explain rises from 0.18 to a peak of 0.44 at 31 to 63 days, and falls to 0.06 at the oldest ages." src="../../figures/learning-by-age.light.svg" width="720">
</picture>

**Reading.** The error of what a pawn expected fell to a third of its early size. Much of that fall belongs to the rewards, which shrank by more: measured against how much rewards vary, expectations were best between 31 and 63 game days of age and at the oldest ages were hardly better than a constant guess.

**Limit.** A falling error alone is no proof of learning. The rules, the models and the reward’s own counts changed during these lives, and no pawn lived without learning to compare with.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/learning-by-age-offline.dark.svg">
  <img alt="Two charts with three age bins: 0 to 1, 1 to 3 and 3 to 7 game days. The absolute error falls from 0.167 to 0.145, from 0.136 to 0.109 and from 0.103 to 0.098. The share explained rises from −0.45 to −0.28, from −0.79 to −0.39 and from −0.27 to −0.08, all below zero." src="../../figures/learning-by-age-offline.light.svg" width="720">
</picture>

**Reading.** Expectations explained clearly more once a new situation began from what the pawn had learned elsewhere, and still did worse than a constant guess at every age.

**Limit.** The gain is in expectation, not in what the pawns earned. The minds were offline and seven game days is a short life.

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | The error of expectation falls with age by more than the rewards themselves shrink. |
| Assigned | None in the living world. Offline, the same six seeds before and after. |
| Unit of analysis | pawn |
| Independent units | 9 living pawns; 36 offline pawns in 6 worlds |
| Arms | none (living world) · before and after a new context starts from like contexts (offline) |
| Window | age bins that double, in game days |
| Rule or primary measure | Share explained: one less the squared error over the variance within a pawn. |

## What was measured

| Measure | Value | Against | Unit | Uncertainty | n | Role |
| --- | --- | --- | --- | --- | --- | --- |
| [Reward an outcome at 3 to 7 game days](../../measures.md#reward-per-outcome) | 0.17 |  | reward units |  | 9 pawns | Descriptive |
| [Reward an outcome at 255 to 511 game days](../../measures.md#reward-per-outcome) | 0.03 |  | reward units |  | 9 pawns | Descriptive |
| [Error of expectation at 3 to 7 game days](../../measures.md#prediction-error) | 0.074 |  | reward units |  | 9 pawns | Descriptive |
| [Error of expectation at 255 to 511 game days](../../measures.md#prediction-error) | 0.025 |  | reward units |  | 9 pawns | Descriptive |
| [Share explained at 3 to 7 game days](../../measures.md#share-explained) | 0.18 |  | share |  | 9 pawns | Primary |
| [Share explained at 31 to 63 game days, the best bin](../../measures.md#share-explained) | 0.44 |  | share |  | 9 pawns | Primary |
| [Share explained at 255 to 511 game days](../../measures.md#share-explained) | 0.06 |  | share |  | 9 pawns | Primary |
| [Offline, first game day: share explained before and after the change](../../measures.md#share-explained) | −0.28 | −0.45 | share | ±0.12 (95 % confidence interval) | 36 pawns | Secondary |

## What it does not show

- There is no living pawn without learning to compare with, so this is no measure of learning.
- The rules, the models and the reward’s counts changed during these lives.
- Rewards shrink because their largest part, newness, fades. Expectation then has less to explain.
- Age and calendar date go together: every pawn is of nearly the same age.

## What came of it

Raw surprise was given up as a measure of learning to learn.

## Corrections

| Was said | Now read as |
| --- | --- |
| Offline, expectations explain more with age. | They do worse than a constant at every age read, before and after the change. The change narrowed the gap. |

## Related

- [One expectation for choosing and for learning](../2026-11/one-expectation.md)
- [A first model of outcomes, learned from a pawn’s own record](./learned-outcome-model.md)

## Source

The project’s own research record of 22 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
