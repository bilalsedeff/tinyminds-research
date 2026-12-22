# What drawing an option that instinct disliked brings

*When the policy draws an option System 1 rated very low, does the pawn lose by it?*

**In short.** No cost of drawing unlikely options was found, and no harm of model-written memories to a decision’s return.

|  |  |
| --- | --- |
| Evidence | **Working** · = no measurable difference |
| Obtained by | Replay on records |
| Standing today | In the living world |
| Period | 2026-12-07 |
| World | The living world’s decisions kept on 7 December. |
| Minds | System 1: jev-1.13.0. System 2: a local 9B model (qwen3.5-9b). |
| Numbers | Checked against the project’s own record |
| Topics | [Two systems of thought](../../topics/two-systems.md) · [Reward and the choice of acts](../../topics/reward-and-action.md) |

## How it was done

|  |  |
| --- | --- |
| Assigned | The policy’s own random draw. |
| Unit of analysis | decision, compared within pawns |
| Independent units | 9 pawns |
| Arms | an option rated at most 0.01 · another option |
| Counts | 4,053 decisions drawn by the policy |

## What was measured

| Measure | Value | Difference | Unit | Uncertainty | n | Role |
| --- | --- | --- | --- | --- | --- | --- |
| [What the intention brought](../../measures.md#advantage) |  | **+0.012** | reward units | ±0.020 (95 % confidence interval) | 9 pawns | Primary |
| [Randomized decisions comparing thought with instinct, no difference seen](../../measures.md#count) | 231 |  | decisions |  |  | Secondary |
| [Share of model-written memory shown, against the return](../../measures.md#correlation) |  | **0.024** | r | ±0.029 (95 % confidence interval) | 4,581 decisions | Secondary |

## What it does not show

- The return is the pawn’s own reward. A new act is paid for being new, which favours the unlikely draw.
- Associations within one record, read once.

## What came of it

The policy’s draw was left as it is.

## Related

- [What deliberation by a language model adds to a decision](./worth-of-thought.md)
- [What memory keeps, and what it brings to a decision](./what-memory-keeps.md)

## Source

The project’s own research record of 7 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
