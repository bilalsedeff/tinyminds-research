# How much does what was learned weigh in a choice?

*If the learned worth of acts is taken out of a decision, how far do the chances of its options move?*

**In short.** Little. What a pawn has learned an act to be worth moved the chances of its options by 0.016 on average. It decides near ties and leaves the rest to System 1, whose preferences span about a hundred times as much.

|  |  |
| --- | --- |
| Evidence | **Working** · does not compare |
| Obtained by | Replay on records |
| Standing today | In the living world |
| Period | 2026-12-12 to 2026-12-19 |
| World | The living world’s own decisions, reckoned again from the values each pawn held at the time. |
| Minds | System 1: jev-1.13.0, its kept answers. No model was asked again. |
| Numbers | Taken from a report and not computed again |
| Topics | [Two systems of thought](../../topics/two-systems.md) · [Reward and the choice of acts](../../topics/reward-and-action.md) |

## How it was done

|  |  |
| --- | --- |
| Unit of analysis | decision |
| Independent units | nine pawns; decisions are not independent |
| Arms | the policy as it was · the same without the learned worth |
| Window | 18,790 decisions whose stored expectation was reproduced to 0.01; 18,770 of them hold two or more tried options |

## What was measured

| Measure | Value | Unit | n | Role |
| --- | --- | --- | --- | --- |
| [Probabilities moved when the learned worth is left out](../../measures.md#tv-distance) | 0.016 | total variation | 18,770 decisions | Primary |
| [Most likely option changed by the learned worth](../../measures.md#share) | 2.9 | % | 18,770 decisions | Secondary |
| [Pairs turned where System 1 all but tied them](../../measures.md#share) | 9.4 | % | 5,012 pairs | Secondary |
| [Pairs turned where System 1 told them clearly apart](../../measures.md#share) | 0.0 | % | 345,252 pairs | Secondary |

## What it does not show

- It takes out one channel of learning. Memories, beliefs, skills and rules also reach System 1, through its words, and they stayed in.
- It reckons single decisions again and follows none of them further. It says nothing about benefit.
- Decisions thought over by System 2 and steps taken without a model were not measured.

## What came of it

No change. Giving the learned worth more weight would not have told futile acts from reliable ones, since their stored worths are alike.

## Corrections

| Was said | Now read as |
| --- | --- |
| A distance of 0.075 is an upper bound for what the learned worth does. | It is no bound, since parts can cancel. The comparable figure is 0.055, for everything beside System 1 and its temperature. |

## Related

- [Why old, reliable acts rank below young, futile ones](./value-order-and-age.md)
- [What drawing an option that instinct disliked brings](./conflict-with-instinct.md)
- [What the reward pays for](./what-the-reward-pays-for.md)

## Source

The project’s own research record of 19 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
