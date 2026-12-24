# Telling System 2 what its pawn’s own tries came to

*If System 2 is shown, at its decision, what each option brought its pawn before, does it choose the futile ones less often?*

**In short.** Shown what each option had brought its pawn before, System 2 acted on one that had come to nothing in 4.5 % of its decisions, against 8.0 % without. It is a benefit to this one kind of choice, and the clearest effect of any change yet measured in the living world.

|  |  |
| --- | --- |
| Evidence | **Helpful** · ▲ benefit |
| Obtained by | Live randomized trial |
| Standing today | In the living world |
| Period | 2026-12-11 to 2026-12-18 |
| World | The living world, nine pawns. |
| Minds | System 1: jev-1.13.0. System 2: a local 9B model (qwen3.5-9b). |
| Numbers | Checked against the project’s own record |
| Topics | [Two systems of thought](../../topics/two-systems.md) · [Reward and the choice of acts](../../topics/reward-and-action.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../figures/own-tries.dark.svg">
  <img alt="Four differences with 95 percent intervals, in percentage points. Acting on an option that had come to nothing: −3.5, from −5.0 to −2.0. A first step that came to nothing: −3.4, from −5.8 to −0.9. Acting on an option with a gain: +5.6, from +3.2 to +8.0. Acting elsewhere when the first choice leaned futile: +12.8, from +0.8 to +24.8." src="../../figures/own-tries.light.svg" width="720">
</picture>

**Reading.** Yes, at the choice: shown its own record, System 2 chose less often what had come to nothing before. This is the clearest effect of any change yet measured in the living world.

**Limit.** The words changed a choice, not a life. Needs, survival and reward were not its measures, and nothing the pawn keeps was changed. The three secondary readings are uncorrected for their number.

## How it was done

|  |  |
| --- | --- |
| Question or expectation beforehand | It acts less often on an option that has come to nothing. |
| Assigned | By a coin of each deliberation, before anything is put to the model. |
| Unit of analysis | deliberation, compared within pawns |
| Independent units | 9 pawns in one world |
| Arms | the words shown · the words left out |
| Counts | 3,428 deliberations, 1,761 shown and 1,667 not |
| Window | a week, read once on the date fixed beforehand |
| Rule or primary measure | Primary: acting on an option whose words say nothing came of it. Read by intention to treat. The shares are pooled over all deliberations. The difference and its interval are the mean of nine differences, one a pawn, with a Student t interval over pawns. |

## What was measured

| Measure | Value | Against | Difference | Unit | Uncertainty | n | Role |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Acted on an option whose words said nothing came of it](../../measures.md#choice-share) | 0.045 | 0.080 | **−0.035** | share | −0.050 to −0.020 (95 % confidence interval) | 1,761 and 1,667 | Primary |
| [First step came only to nothing or to a hurt](../../measures.md#choice-share) |  |  | **−0.034** | share | −0.058 to −0.009 (95 % confidence interval) |  | Secondary |
| [Acted on an option whose words named a gain](../../measures.md#choice-share) |  |  | **+0.056** | share | +0.032 to +0.080 (95 % confidence interval) |  | Secondary |
| [Acted on another option, where the first choice leaned futile](../../measures.md#choice-share) |  |  | **+0.128** | share | +0.008 to +0.248 (95 % confidence interval) |  | Secondary |

## What it does not show

- What was assigned is the showing of earlier results at the decision, and what improved is this choice. Lasting learning, the quality of a life and survival were not measured and wait for tests of their own.
- What is shown is kept and put into words outside the model. The model does not learn from one deliberation to the next.
- The world was paused for part of the week, and one unrelated change of the world fell within it.
- The secondary measures are uncorrected for their number.

## What came of it

Since 19 December every deliberation that has such words is shown them.

## Related

- [What deliberation by a language model adds to a decision](./worth-of-thought.md)
- [Rules and conclusions held against what followed](./conclusions-and-rules-weighed.md)
- [What a pawn does after an act that came to nothing](./after-an-empty-act.md)
- [Telling System 1 what its last acts came to](./the-result-in-the-request.md)
- [A pawn’s own goal and the acts that came to nothing](./the-goal-and-the-empty-act.md)
- [Case: Sylvaren and the rain](../../cases/sylvaren-and-the-rain.md)

## Source

The project’s own research record of 18 December 2026.

---

<sub>[How to read a study](../../methods/README.md) · [How the numbers were checked](../../methods/how-the-numbers-were-checked.md)</sub>
