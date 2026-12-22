# Can a condition be learned from a pawn’s own record?

*Could a forecaster that may split its own record by the weather learn that rain puts out a fire?*

**In short.** The record holds the lesson and a small learner can find it. No pawn has this learner today, so rain is still not among the reasons a pawn’s own cells can give.

|  |  |
| --- | --- |
| Evidence | **Not shown** · ▲ benefit |
| Obtained by | Replay on records |
| Standing today | Offline only |
| Period | 2026-12-21 |
| World | The living world’s kept rubs, and Sylvaren’s acts to make fire, forecast in the order they were lived. |
| Minds | None asked. A prototype outside the engine. |
| Numbers | Checked against the project’s own record |
| Topics | [Imagination and learned predictions](../../topics/mental-simulation.md) · [Memory and belief](../../topics/memory-and-belief.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/sylvaren-and-the-fire.dark.svg">
  <img alt="Four rows of marks along time, one for each kind of sky. Filled marks are decisions in which a fire skill was chosen. In rain, five of sixteen before the reflection of 15:47 and one of twenty-nine after it. In other weather, twelve of eighty-seven before and eight of eighty-nine after." src="../../figures/sylvaren-and-the-fire.light.svg" width="720">
</picture>

**Reading.** In rain it chose a fire skill in 5 of 16 such decisions before its reflection of 21 December and in 1 of 29 after.

**Limit.** This is one pawn’s history read afterwards. The rainy decisions before the reflection fell within two short spells, so they are far fewer than sixteen independent observations, and nothing here shows that the reflection caused the change.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/a-condition-from-evidence.dark.svg">
  <img alt="Left, two bars: none of 538 attempts lit in rain, 272 of 579 lit in dry weather. Right, surprise of three forecasters in nats: 0.563 with no condition, 0.410 with a learned condition and 0.362 with the condition given." src="../../figures/a-condition-from-evidence.light.svg" width="720">
</picture>

**Reading.** The record holds the lesson: not one of 538 attempts in rain was lit. A learner allowed to split its record by the weather found it, and closed most of the gap to one told the rule.

**Limit.** The forecaster is an offline prototype that no pawn has. Its forecasts were judged on one pawn’s acts, and a better forecast has not been shown to change a choice.

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | A learned split predicts better than a record without conditions. |
| Unit of analysis | act |
| Independent units | one pawn; 1,117 rubs of all pawns for the counts |
| Arms | A, no condition · B, the condition given · C, the condition learned |
| Window | the acts kept to 21 December |
| Rule or primary measure | Log loss of the forecast made before each act. |

## What was measured

| Measure | Value | Against | Unit | n | Role |
| --- | --- | --- | --- | --- | --- |
| [Rubs in rain that lit](../../measures.md#success-count) | 0 |  | of 538 | 538 rubs | Descriptive |
| [Rubs in dry weather that lit](../../measures.md#success-count) | 272 |  | of 579 | 579 rubs | Descriptive |
| [Surprise with no condition](../../measures.md#log-loss) | 0.563 |  | nats an act |  | Primary |
| [Surprise with the condition learned](../../measures.md#log-loss) | 0.410 | 0.563 | nats an act |  | Primary |
| [Surprise with the condition given](../../measures.md#log-loss) | 0.362 | 0.563 | nats an act |  | Secondary |

## What it does not show

- One pawn’s acts and one condition, chosen because it was known to matter.
- Rubs in one shower follow one another closely, so 538 is not 538 independent trials.
- A better forecast has not been shown to change a choice.

## What came of it

The prototype was kept as research. Whether it is built is a decision of its own.

## Related

- [A first model of outcomes, learned from a pawn’s own record](./learned-outcome-model.md)
- [How the lighting of fires spread](../2026-11/what-catches-fire.md)
- [Case: Sylvaren and the rain](../../cases/sylvaren-and-the-rain.md)

## Source

The project’s own research record of 21 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
