# Measurements

What has been measured, how, and what each number can support. Results that showed nothing or showed harm are listed with the rest.

This page is a short start. Every published study, measure and figure is in the [research library](../research-library/README.md), and the state of the evidence is set out as one document in the [Scientific Research Compendium](../research-library/compendium/README.md).

Three kinds of evidence appear here and are never pooled:

- **Offline worlds** run on a virtual clock with simple stand-ins for minds. They test physics, stability and the forms of learning, and not language models.
- **Controlled scenes** set up one situation many times and time what follows.
- **The living world** is one history with nine living pawns and real models. It shows that something works. A comparison inside it needs randomisation to show more, and even then it is one world.

## 1. The comparison with a baseline

*Does a change make ordinary life materially worse?*

Three offline worlds are run and their mean survival and needs are compared with a stored baseline. A change passes if every measure is at least 0.9 of the baseline.

| Measure | Baseline, 27 Oct 2026 | 22 Dec 2026 | Ratio |
| --- | ---: | ---: | ---: |
| Survival, share alive (0 to 1) | 1.00 | 1.00 | 1.00 |
| Hunger satisfied (0 to 100) | 94.96 | 97.1 | 1.02 |
| Thirst satisfied (0 to 100) | 92.40 | 95.9 | 1.04 |
| Shelter (0 to 100) | 83.16 | 94.8 | 1.14 |
| Health (0 to 100) | 96.66 | 99.0 | 1.02 |
| Energy (0 to 100) | 80.49 | 81.8 | 1.02 |
| Company (0 to 100) | 75.03 | 82.1 | 1.09 |
| Curiosity satisfied (0 to 100) | 98.24 | 98.9 | 1.01 |

Higher is better in every row. The ratio is the later value over the baseline.

| | |
| --- | --- |
| Design | Three fixed seeds; 6 pawns; 24 game hours each |
| Minds | Simple stand-ins for both systems, no language model |
| Uncertainty | Not computed. Three seeds are too few for a useful interval |

**What it supports.** The version of that day causes no large loss in these conditions.

**What it does not.** It is not evidence of intelligence, adaptation or benefit. A day is short, food is plentiful, and everyone lives under both versions, so survival cannot tell them apart. Nearly two months of changes lie between the columns, many of them to physics, and none can be credited with a difference. [Study](../research-library/studies/2026-12/no-regression-gate.md)

## 2. How quickly a pawn meets a blow

*When one pawn strikes another, how long until the victim's mind responds?*

| The victim was | What it was doing ended, before | after | New act begun, before | after |
| --- | ---: | ---: | ---: | ---: |
| Waiting on System 2 | 3,527 | 2 / 8 | 9,100 / 9,838 | 364 / 623 |
| Waiting on System 1 | one in ten | 3 / 10 | kept its old choice | 348 / 865 |
| Reflecting | never | 4 / 7 | 3,924 / 4,552 | 398 / 955 |
| At rest | 22 / 71 | 8 / 47 | 5,444 / 5,813 | 454 / 822 |
| Asleep | 27 / 88 | 14 / 56 | 5,401 / 5,592 | 5,428 / 6,009 |

Milliseconds; median / 95th percentile where both were recorded. Ten blows a state were planned. All were struck before the change; after it, eight of ten in those waiting on System 2. Simulated models answered in 300 ms (System 1) and 5 s (System 2), 22 December 2026. The new decision itself was asked for after 17 to 61 ms (medians by state).

These are controlled scenes. Two blows have been read in the living world since, both on 22 December 2026. One struck a pawn that was itself fighting, which by the rule of that day went on with its own act, here for another 120 seconds. Since 23 December an attack ends too. The other struck a sleeper, which decided within a second to sleep on. In the scenes a sleeper, spent as it was, still took over five seconds to begin a new act. Faster is not wiser: how well pawns answer blows has not been measured. [Study](../research-library/studies/2026-12/blow-and-reaction.md)

## 3. Models in the living world

| | Value | Basis |
| --- | --- | --- |
| System 1 response | 0.25 s median, 0.62 s at the 95th percentile | 4,214 decisions |
| System 2 response when consulted | about 12 s median | 555 decisions |
| Acts carried on with no model call | 49 % | a sample of November |
| Acts from a skill | 12 % | same |
| Acts that were System 1's favourite | 27 % | same |
| Acts for which System 2 was asked | 14 % | same |

The shares overlap and are not meant to add up. The two halves of the table come from different periods and should not be combined.

## 4. Does deliberation help?

In the living world, decisions that deserve thought are sometimes held back at random, so that thinking can be compared with not thinking.

| | |
| --- | --- |
| Result | −0.0065 ± 0.0208 for thinking less not thinking, in reward per game hour against its expected rate. The margin is one that holds at every look (an *anytime* margin) |
| Size | 2,253 and 2,381 decisions, to 22 December 2026 |
| Reading | No measurable benefit. That is no proof that the two are equal |
| Limits | Decisions of the same nine pawns are not independent, and the pooled margin ignores that. The reward is the project's own and may miss what thought is good for. Another model may differ |

This is a result about deliberation, which is not itself a way of learning. [Study](../research-library/studies/2026-12/worth-of-thought.md)

What System 2 is *told* has mattered. For a week from 11 December a coin decided, at each deliberation that had such a record, whether System 2 was shown what each option had brought this pawn before.

| | |
| --- | --- |
| Result | It acted on an option that had come to nothing in 4.5 % of decisions when shown, and in 8.0 % when not: −3.5 points, 95 % interval −5.0 to −2.0 |
| Size | 3,428 deliberations of nine pawns in one living world, 1,761 shown and 1,667 not |
| How it was reckoned | The two shares are pooled over all deliberations, whatever was chosen. The difference and its interval are the mean of nine differences, one a pawn, with Student's t over pawns. The measure, the rule and the day of the one reading were fixed beforehand |
| Reading | A benefit to this choice |
| Limits | What was assigned is the showing of the record at the decision. The model keeps nothing from it. Needs, survival and lasting learning were not measured |

The two trials are apart: they ask different questions, on different decisions, with different measures. [Study](../research-library/studies/2026-12/own-tries.md)

## 5. Mechanisms written beforehand, with a measured effect

Most of these learn nothing. They are listed apart so that their results are not mistaken for learning.

| Mechanism | Comparison, offline | Result |
| --- | --- | --- |
| [Walks that go on until something is found](../research-library/studies/2026-11/excursions.md) | 6 paired seeds, 6 pawns, 48 game hours | 306 ± 66 fewer System 1 decisions (17 %); shelter +6.4 ± 2.2. Pawns were lonelier in the comparison with the baseline |
| [A field remembered as one place](../research-library/studies/2026-11/a-field-is-one-place.md) | 4 seeds, 6 pawns, 60 game hours | Pawns who believed in some water: 58 % to 96 %. Thirst satisfied +5.2 ± 4.3 |
| [Foresight of the hands](../research-library/studies/2026-11/foresight-in-the-decision.md) | 3 seeds run once each, 72 game hours; then 16 paired seeds, 24 hours | Injuries 24, 4 and 0 became 0, 2 and 0. No need moved over the 16 |

All ran before the project's rules for experiments were adopted and count as preliminary. Foresight uses the world's true laws, with only the trust in it learned, so fewer injuries are not evidence of a learned model of the world.

## 6. Ways of learning

Read on 27 November 2026, unless dated otherwise.

| Mechanism | Comparison | Result |
| --- | --- | --- |
| [Learned notes shown to the mind](../research-library/studies/2026-11/notes-trial.md) | Randomised in the living world, note by note | Of 120 notes with enough tries to be judged, none clearly helped or harmed |
| [Tuning of its own settings while awake](../research-library/studies/2026-11/paired-mechanism-gates.md) | 16 seeds, offline | No need moved |
| Skill formation | 16 seeds, offline | No need moved |
| Social learning | 16 seeds, offline | No need moved |
| [Plans named by System 2](../research-library/studies/2026-12/plans-trial.md) (deliberation, not learning) | Randomised in the living world | Fewer futile acts, and also fewer goals completed and fewer recoveries. Not shown to help |
| [Revision of the mind in dreams](../research-library/studies/2026-12/dreams-and-harness-revision.md) | Every candidate in the living world, to 22 December | 1 of 205 adopted. This is a rate of acceptance, not a measure of benefit |

The offline studies used minds that cannot fully read what was learned, so "no need moved" is weak evidence of no effect. It is certainly no evidence of an effect.

## 7. Memory and knowledge

| Question | Result | Study |
| --- | --- | --- |
| What comes to mind? | 68 % supported insights of the pawn's own, 4 % lived episodes, over 5,313 decisions | [What memory keeps](../research-library/studies/2026-12/what-memory-keeps.md) |
| Do pawns use what others left? | 36 % of 1,062 takes picked up something another pawn's act had left | [Earlier acts](../research-library/studies/2026-12/earlier-acts.md) |
| Could a condition be learned from the evidence they have? | Yes, by an offline prototype. Over 1,117 rubs, log loss fell from 0.563 to 0.421 when a learner could choose one condition from what the pawn perceived at its decision, a gain of 0.142 (0.121 to 0.163, 90 %) | [A condition from evidence](../research-library/studies/2026-12/a-condition-from-evidence.md) |

The prototype in the last row is offline. No pawn has it. The 538 rubs in rain among them all failed and all were made in the open, so this evidence cannot show what a roof would change.

## 8. A change that did harm

The reward includes a bonus for novelty. It seemed to make old habits look better than they were, so a variant moved the bonus to the moment of choice.

| | Learned (kept) | At the choice |
| --- | ---: | ---: |
| Different results known, for each pawn | 43.3 | 38.8 |

The difference was −4.5 (90 % interval, unpaired, −7.7 to −1.4). Six seeds were run both ways, six pawns for 144 game hours each, by a rule written before any was run. The futile repeats it was meant to reduce did not fall. The variant stays off. [Study](../research-library/studies/2026-12/novelty-at-the-choice.md)

## Reading a comparison

- One primary measure, the size that would matter, the number of worlds and the deciding rule are written before any world is run.
- The unit is the world. Six pawns in one world are not six samples.
- The same version and seed give the same world. A different version may give a different world with no change in behaviour, so seeds are not automatically matched pairs.
- An interval names its kind and its level. A margin that holds at every look is wider than one meant for a single look.

[How a design is judged](../research-library/methods/design-and-uncertainty.md) · [What each measure means](../research-library/measures.md)
