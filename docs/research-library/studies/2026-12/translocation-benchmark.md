# Set down far from what they know

*Does a kept map shorten recovery from hunger after a pawn is set down away from it?*

**In short.** The distances meant to be a ladder of difficulty tested the engine’s search for a way instead of the pawns’ maps. The benchmark was not calibrated.

|  |  |
| --- | --- |
| Evidence | **Not shown** · ? insufficient data |
| Obtained by | Offline simulation |
| Standing today | Research only |
| Period | 2026-11-30 to 2026-12-01 |
| World | One offline development world, its pawns set down 200, 400 and 800 tiles off. |
| Minds | System 1: offline heuristic. System 2: offline template. |
| Numbers | Checked against the project’s own record |
| Topics | [Methods and validity](../../topics/methods-and-validity.md) · [Memory and belief](../../topics/memory-and-belief.md) |

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | Knowledge of the land shortens recovery. |
| Assigned | One world copied for every arm. |
| Unit of analysis | world |
| Independent units | 1 development world |
| Arms | the land let go · naive · reflex only |
| Seeds | 9 |
| Window | 48 game hours |
| Rule or primary measure | A reading of the instrument. It decides nothing. |

## What was measured

| Measure | Value | Unit | Role |
| --- | --- | --- | --- |
| [Pawns the engine could walk to the nearest food they believed in, set down 400 tiles off](../../measures.md#reach-share) | 2 | of 6 | Primary |
| [The same at 800 tiles](../../measures.md#reach-share) | 0 | of 6 | Primary |

## What it does not show

- One world on a development seed.
- A pawn’s beliefs hold true coordinates, so a pawn set down elsewhere is never lost. Finding one’s bearings is not tested.

## What came of it

No calibration was recommended. The limit of the engine’s search was found through it and its words repaired.

## Corrections

| Was said | Now read as |
| --- | --- |
| Proposed: 400 tiles, alone. | At 400 tiles the engine could reach known food for two pawns in six, so that distance tests the search. |

## Related

- [Walks the engine could not find](./walk-reach.md)
- [The first experiment: no world hard enough and fit to live in](../2026-11/first-experiment-calibration.md)

## Source

The project’s own research record of 1 December 2026. The record and the world data behind it are private.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
