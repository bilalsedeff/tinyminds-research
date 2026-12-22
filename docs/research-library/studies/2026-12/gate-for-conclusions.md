# Judging a conclusion in company and alone

*Does the small model judge a claim better when it reads the claim alone?*

**In short.** Half of the unsupported claims pass the living gate. Judged alone nearly all of them stop, and two thirds of the good ones with them: the scores shift, and the ranking is not clearly better.

|  |  |
| --- | --- |
| Evidence | **Not shown** · ◆ mixed |
| Obtained by | Replay on records |
| Standing today | Offline only |
| Period | 2026-12-10 to 2026-12-15 |
| World | Fifty-five conclusions of the living world, labelled by hand. |
| Minds | System 1: jev-1.13.0. |
| Numbers | Checked against the project’s own record |
| Topics | [Sleep, reflection and self-revision](../../topics/sleep-and-self-revision.md) · [Memory and belief](../../topics/memory-and-belief.md) |

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | Fewer unsupported claims pass when each is judged alone. |
| Assigned | Every claim judged both ways. |
| Unit of analysis | claim |
| Independent units | 55 claims, 14 of them supported |
| Arms | in company · alone |
| Rule or primary measure | Wrong claims accepted and right claims lost at the bar of 0.6. |

## What was measured

| Measure | Value | Difference | Unit | Uncertainty | Role |
| --- | --- | --- | --- | --- | --- |
| [Unsupported claims accepted, in company](../../measures.md#count) | 20 |  | of 41 |  | Primary |
| [Unsupported claims accepted, alone](../../measures.md#count) | 3 |  | of 41 |  | Primary |
| [Supported claims accepted, in company](../../measures.md#count) | 13 |  | of 14 |  | Primary |
| [Supported claims accepted, alone](../../measures.md#count) | 5 |  | of 14 |  | Primary |
| [Area under the ROC curve, alone less in company](../../measures.md#auc) |  | **+0.061** | area | −0.069 to +0.189 (95 %, bootstrap confidence interval) | Secondary |

## What it does not show

- Fifty-five claims, fourteen of them good, labelled by one reader.
- Choosing a new bar on the same claims would fit them and prove nothing.

## What came of it

Neither the question put to the judge nor the bar was changed.

## Related

- [What memory keeps, and what it brings to a decision](./what-memory-keeps.md)
- [Rules and conclusions held against what followed](./conclusions-and-rules-weighed.md)

## Source

The project’s own research record of 15 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
