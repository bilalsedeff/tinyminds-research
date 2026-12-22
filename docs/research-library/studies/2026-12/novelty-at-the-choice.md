# Paying for novelty at the choice instead of in the reward

*If newness is weighed when an act is chosen and no longer paid when it ends, do pawns repeat fewer futile acts?*

**In short.** The change did not lower futile repeats, and pawns came to know a tenth fewer results. It was not built.

|  |  |
| --- | --- |
| Evidence | **Not shown** · ? uncertain |
| Obtained by | Offline simulation |
| Standing today | Offline only |
| Period | 2026-12-20 |
| World | Offline worlds of 144 game hours, one version of the program, the arm a setting. |
| Minds | System 1: offline heuristic. System 2: offline template. |
| Numbers | Computed again from the kept records |
| Topics | [Reward and the choice of acts](../../topics/reward-and-action.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/novelty-at-the-choice.dark.svg">
  <img alt="Two slope charts with six seeds each. Futile repeats as a share of the acts of the hands go from a mean of 0.075 to 0.098, with seeds moving in both directions. Different results known by a pawn go from 43.3 to 38.8, falling in five of six seeds." src="../../figures/novelty-at-the-choice.light.svg" width="720">
</picture>

**Reading.** No fall was shown. The primary measure moved the wrong way with a wide interval, and pawns came to know fewer different results, which the rule set beforehand counts as harm.

**Limit.** The −10.5 % is a secondary, guarding measure. Six game days were too short for the fault the change repairs: in both arms the reliable act was already valued above the fruitless one in 99 % of pairs.

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | Futile repeats fall, because the reward no longer teaches that they pay. |
| Assigned | Each seed run once in each arm. |
| Unit of analysis | world |
| Independent units | 6 seeds in 2 arms, 12 worlds |
| Arms | newness in the reward (default) · newness at the choice |
| Seeds | 7, 9, 11, 19, 42, 1234 |
| Window | 144 game hours |
| Rule or primary measure | Primary: futile repeats as a share of the acts of the hands, unpaired unless the arms go together by seed. |

## What was measured

| Measure | Value | Against | Difference | Unit | Uncertainty | n | Role |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Futile repeats, share of the acts of the hands](../../measures.md#futile-repeat-share) | 0.098 | 0.075 | **+0.022** | share | −0.024 to +0.068 (90 %, unpaired confidence interval) | 6 and 6 worlds | Primary |
| [Different results known, a pawn](../../measures.md#different-results) | 38.8 | 43.3 | **−4.5** | results a pawn | −7.7 to −1.4 (90 %, unpaired confidence interval) | 6 and 6 worlds | Secondary |
| [Reward of an outcome from practice](../../measures.md#reward-per-outcome) | 0.077 | 0.083 | **−0.006** | reward units | −0.009 to −0.003 (90 %, unpaired confidence interval) | 6 and 6 worlds | Secondary |

## What it does not show

- The interval of the primary measure also allows a fall of a third, so this is no proof of no effect.
- The offline System 1 reads no learned value, so only part of a mind was tested.
- The two worlds of a seed ran against each other on the primary measure (correlation −0.92), so it is read unpaired.
- The fall in results known is a secondary outcome among a dozen, uncorrected for their number.

## What came of it

Newness stays in the reward. The form was not carried further.

## Corrections

| Was said | Now read as |
| --- | --- |
| The stored worth of acts ranks a reliable act above a futile one in only 27 % of pairs. | Among acts done about equally often it is right in 84 %. The disorder comes from age: old, reliable acts are ranked below young, futile ones. |

## Related

- [What the reward pays for](./what-the-reward-pays-for.md)
- [Why old, reliable acts rank below young, futile ones](./value-order-and-age.md)

## Source

The project’s own research record of 20 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
