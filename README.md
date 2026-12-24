<p align="center">
  <img src="docs/assets/branding/wordmark.svg" alt="TinyMinds.ai" width="560">
</p>

<h1 align="center">TinyMinds — Artificial Life Research</h1>

<p align="center">
  An artificial world of autonomous agents, built to study what a mind can learn from its own life.
</p>

<p align="center">
  <a href="docs/research-library/README.md">Research library</a> ·
  <a href="docs/research-library/figures/README.md">Figures</a> ·
  <a href="docs/research-library/milestones.md">Milestones</a> ·
  <a href="docs/introduction/gallery.md">Gallery</a> ·
  <a href="docs/architecture/README.md">Architecture</a> ·
  <a href="docs/introduction/measurements.md">Measurements</a> ·
  <a href="docs/research-library/compendium/README.md">Compendium</a> ·
  <a href="docs/introduction/faq.md">Questions</a>
</p>

<p align="center">
  <a href="docs/assets/screenshots/world-shore-and-speech.webp"><img src="docs/assets/screenshots/world-shore-and-speech.webp" alt="Three pawns between a beach and a field of wild wheat. Elena is speaking; a dashed bubble holds what Grukha was thinking when it chose its act." width="100%"></a>
</p>

<p align="center"><sub>Elena talks to a companion while Grukha thinks about its shelter. The solid bubble was said aloud. The dashed one is a thought that only the observer can read. <i>Replay</i> of the living world, 22 December 2026.</sub></p>

> This repository contains the studies, figures and selected observations of TinyMinds.

## What is TinyMinds?

TinyMinds is an experimental artificial life simulation with a world you can watch. Its pixel-art land of grass, forest, marsh, mountain and sea is about two kilometres on a side, and a small group of characters live in it. We call them *pawns*. Each has a body that grows hungry, tired and cold, senses with a limited reach, a memory of what happened to it, and a mind of its own. They make their own decisions. There are no player commands and no way to win.

The project asks how far an agent can get when it has to learn about its world by living in it. A pawn is not told how to make fire, that rain can prevent it, or whom to trust. It can look, try, remember, talk, and be wrong. The world supplies physics and a small set of innate acts. It contains no professions, no recipes, no currency and no institutions. If any of those ever appear, they will have to come from the pawns.

One rule divides the work:

> The engine provides physics and primitives. The mind decides what to try. The engine decides what happens.

Language models take part in the mind and never in the physics. A model may choose to strike an oak with an axe. How deep the cut goes follows from the axe, the arm and the wood.

**Where the project stands.** In the longest-lived world nine pawns are alive and one has died. Perception, memory, beliefs, skills, conversation and several ways of learning are built and working. One use of experience has shown a measurable benefit against a control, and only for a choice: told what each option had brought its pawn before, the slow part of a mind picked what had come to nothing less often. That anything learned lasts, or makes a life longer or better, has not been shown. The sections on [findings](#what-has-been-found) and [limitations](#limitations) say what is and is not known.

## A moment in the world

On the night of 21 December 2026 a pawn called Sylvaren stood in the open, in winter rain, with no roof over it. It held wheat grain, and it owned a skill it had formed weeks earlier from acts it had watched: *rub a wheat patch with grain until it catches fire*.

| | What happened |
| --- | --- |
| **The world** | Mid-winter night, rain, 6.5 °C. Sylvaren was fed and healthy, but its need for shelter had fallen to 22 of 100. |
| **What it perceived** | "Open, easy grassland at night in mid winter, in the rain; shore edge to the northwest", with a wheat patch and ash at its feet. |
| **What came to mind** | Among its memories, one of its own earlier conclusions: that when "the rain threatens our warmth", rubbing for fire wastes effort. |
| **Its options** | 31, from taking the ash to walking to where it last slept. |
| **System 1** | The fast judgement put 74 % of its preference on the fire skill. Learned values and exploration brought that down to 39 %, still the highest. |
| **System 2** | The slow deliberation agreed, and cited the very memory that advised against it. |
| **The act** | Sylvaren rubbed the wheat. |
| **The world's answer** | Nothing. Rain was falling on the one who rubbed. The report said only that nothing had come of it, and not why. |
| **What it recorded** | A failed use of the skill. About two hours later, after this skill and a near-identical one had each lit once in fog, a reflection concluded that friction "is a luxury of dry air". |
| **What followed** | Offered either fire skill in rain, Sylvaren chose one in 5 of 16 decisions before that reflection and in 1 of 29 after. |

<p align="center">
  <a href="docs/assets/screenshots/decision-options-choice-outcome.webp"><img src="docs/assets/screenshots/decision-options-choice-outcome.webp" alt="The observatory's page for this decision, showing options with their probabilities, the choice with its stated reason, and the outcome." width="88%"></a>
</p>

<p align="center"><sub>The same decision as the observer sees it, shortened. The stated reason is text a model wrote beside the choice, and no proof of what caused it. From a <i>copy</i> of the living world.</sub></p>

It would be pleasant to end there, but the record does not allow it. The reflection was recalled in only three later decisions and cited in none. The sixteen rainy decisions before it fell within two short spells, so they are far fewer than sixteen independent observations. Nothing here shows that the reflection changed what Sylvaren did.

What it concluded is also not the law. In this world rain stops friction only where it reaches the pawn: where a roof keeps it off, a rub lights even in the rain. No pawn had ever tried it. The whole story, with its counts and what they cannot show, is [a case of its own](docs/research-library/cases/sylvaren-and-the-rain.md), and the gap it opened became [a research question](docs/research-library/studies/2026-12/a-condition-from-evidence.md): can a mind learn *when* an act works?

## Moments That Excited Me

These are some of the moments I found most exciting while building TinyMinds. Some were small engineering milestones. Others raised questions about what these agents might eventually learn from their own experience. Each one links to the evidence we have, including what remains uncertain.

**Someone cooked a fish** · <sub>15 November 2026</sub>

Sylvaren laid a raw fish on a fire, and it cooked. Half an hour later it ate the fish. There is no recipe for it in the engine, only what heat does to flesh. Only Sylvaren is known to have cooked, 4 times so far. [Read the evidence →](./docs/research-library/milestones.md#first-cooked-meal)

**Dungar walks home** · <sub>16 December 2026</sub>

Dungar finished a roof over a nook it had walled, and went off to other work. Forty-two minutes later it walked some 38 tiles back and slept there. It sounds ordinary, and here it is rare: of 69 nights that can be read, 4 were spent under a roof the sleeper had made. [Read the evidence →](./docs/research-library/cases/the-builder-who-lived-apart.md)

**A fear that travelled** · <sub>12 November 2026</sub>

Three pawns took hold of something burning and were hurt. Two others saw it, three were told, and within three days eight of the nine carried a fear of it. Nothing they were born with says that fire hurts. Most of them also came to believe that it would kill them, which is not true. [Read the evidence →](./docs/research-library/cases/a-fear-that-travelled.md)

**The pawn who became the sower** · <sub>6 November 2026</sub>

Aelindra learned to sow by watching, and taught it to Elena. Four and a half hours later Elena sowed its first patch. By now it has sown 468 of the 1,503 we can count, more than anyone. In one later reading, 96 % of the grain taken from standing patches had been sown by a pawn, and no mind here knows it. [Read the evidence →](./docs/research-library/cases/how-sowing-spread.md)

**A method that lived on in another pawn** · <sub>14 December 2026</sub>

Dungar’s slow mind wrote it a small program for building, and four hours later Grukha took it over. Dungar has since let it go, and Grukha still has it after 44 uses. What passed on is a habit of setting reeds in the ground. No finished roof is known to have come of it. [Read the evidence →](./docs/research-library/cases/the-builder-who-lived-apart.md)

**A mind changes its own settings** · <sub>4 November 2026</sub>

In a dream Vaelith tried a mind that attends closely to five things at once, where its own attended to four. The dream favoured it, and that has been Vaelith’s mind ever since. It is the only one of 205 such proposals that was ever adopted, and whether it made Vaelith’s life any better is not known. [Read the evidence →](./docs/research-library/milestones.md#first-revision-kept)

**Sylvaren and the rain** · <sub>21 December 2026</sub>

Sylvaren kept rubbing for fire in the rain, and nothing burned. That afternoon it wrote that friction “is a luxury of dry air”. Before that, it had chosen fire in 5 of 16 decisions made in the rain. Afterwards it was 1 of 29. Whether the thought changed the choices is exactly what we cannot tell. [Read the evidence →](./docs/research-library/cases/sylvaren-and-the-rain.md)

**A mind is told what it has already tried** · <sub>18 December 2026</sub>

For a week, a coin decided whether the slow part of a mind was told how its pawn’s own earlier tries had gone. When it was told, it picked something known to lead nowhere in 4.5 of a hundred decisions, and in 8.0 when it was not. Nobody gave it an answer, only its own past. It changed choices, and has not yet been shown to change a life. [Read the evidence →](./docs/research-library/milestones.md#told-of-its-own-tries)

[All milestones](docs/research-library/milestones.md) has the rest, and what has not happened yet.

## The world and its physics

<table>
  <tr>
    <td width="50%"><img src="docs/assets/demonstrations/felling-an-oak.gif" alt="A pawn strikes an oak with an axe until the tree falls and leaves wood on the ground." width="100%"></td>
    <td width="50%"><img src="docs/assets/demonstrations/fire-by-friction.gif" alt="A pawn rubs a wheat patch until it catches fire, as the world allowed before 23 December 2026." width="100%"></td>
  </tr>
  <tr>
    <td><sub><b>Felling an oak.</b> Each blow cuts by its energy and the hardness of the wood. The third brings the tree down. <i>Controlled scene.</i></sub></td>
    <td><sub><b>Fire by friction.</b> Rubbing heats a thing that lies in the world. If no rain falls on the one who rubs, it can light. Since 23 December 2026 only two dry, firm pieces do, and no growing plant. <i>Controlled scene, from before that day.</i></sub></td>
  </tr>
</table>

<sub>In a controlled scene the acts are begun from outside and no mind takes part. Such pictures show the physics and not a pawn's choice.</sub>

A tile is one metre. Things are made of materials with density, hardness and heat of combustion, and a small set of innate acts such as *take, strike, rub, join, place* and *look* meets them under one body of physical law. Some consequences:

- **Bodies** spend energy by what they do, lose heat to the air, tire, sicken and heal. A pawn carries what its arms can hold.
- **Plants** regrow along a curve and bear by season. A stock taken to nothing takes long to recover.
- **Weather** moves between clear, overcast, rain and fog. It changes light, sound, cold and fire.
- **Shelter** is built piece by piece from what is at hand. Only a closed room shelters: walls without a gap, a door in the last way out, and ground enough inside to live on. The walls keep the wind off, and a roof the rain.
- **Death** is permanent. Nobody replaces the dead.

<table>
  <tr>
    <td width="33%"><a href="docs/assets/screenshots/biome-plains-lake.webp"><img src="docs/assets/screenshots/biome-plains-lake.webp" alt="Grassland beside a lake." width="100%"></a></td>
    <td width="33%"><a href="docs/assets/screenshots/biome-forest-mountain.webp"><img src="docs/assets/screenshots/biome-forest-mountain.webp" alt="Forest meeting rocky mountain ground." width="100%"></a></td>
    <td width="33%"><a href="docs/assets/screenshots/roofed-shelter.webp"><img src="docs/assets/screenshots/roofed-shelter.webp" alt="A small roofed nook next to an oak." width="100%"></a></td>
  </tr>
  <tr>
    <td><sub><b>Grassland and a lake.</b> <i>Replay.</i></sub></td>
    <td><sub><b>Forest meets mountain.</b> <i>Replay.</i></sub></td>
    <td><sub><b>A roofed nook</b> that a pawn raised. Since 24 December 2026 one like it, open on a side, keeps nothing off. <i>Replay, from before that day.</i></sub></td>
  </tr>
</table>

The page draws what the world holds and adds nothing for decoration. [More pictures](docs/introduction/gallery.md).

## How a mind and its world are joined

<p align="center">
  <a href="docs/architecture/architecture-at-a-glance.webp"><img alt="The whole architecture on one page. A living physical world is perceived in part. Memory, beliefs and a personal world model bring to mind what bears on the moment. A fast system judges and a slow one deliberates where it is worth it. One act goes to the world, and what happened feeds learning, sleep and the skills a pawn makes itself. On the left is what a world starts with, on the right what may emerge, below what only the observer sees." src="docs/architecture/architecture-at-a-glance.webp" width="100%"></a>
</p>

<sub>Select the drawing for its full size. The gold arrows lead to what may emerge: some of it has been seen in part, and none of it is claimed as emergent.</sub>

There is no global turn. Each pawn lives at its own pace, so one can sleep while another argues and a third walks. No model weights are trained while the world runs. What changes with experience is each pawn's own memories, beliefs, values, skills, fears and settings. [The architecture](docs/architecture/README.md) says what each part is for and which parts are models.

## Research questions

1. Can an agent form usable and *conditional* knowledge ("this works, except in the rain") from its own outcomes alone?
2. When is slow deliberation worth its cost, and can an agent learn to tell?
3. Can an agent improve its own way of learning, or only its store of facts?
4. Do different lives make lastingly different minds, beyond the differences agents start with?
5. What has to be true of a world before knowledge accumulates between agents instead of within them?

None is answered. The [research guide](docs/introduction/research-guide.md) connects each to the literature and to our studies, and sets apart what is built, what is asked and what is hoped for.

## What has been found

97 studies, 353 recorded measures and 29 figures. 54 of the studies are negative, mixed or unsettled.

They come from one long-running world and from many short offline ones, and each says which.

### Experience improved one kind of choice

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/research-library/figures/own-tries.dark.svg">
  <img alt="Four differences with 95 percent intervals, in percentage points. Acting on an option that had come to nothing: −3.5, from −5.0 to −2.0. A first step that came to nothing: −3.4, from −5.8 to −0.9. Acting on an option with a gain: +5.6, from +3.2 to +8.0. Acting elsewhere when the first choice leaned futile: +12.8, from +0.8 to +24.8." src="./docs/research-library/figures/own-tries.light.svg" width="720">
</picture>

**Reading.** Yes, at the choice: shown its own record, System 2 chose less often what had come to nothing before. This is the clearest effect of any change yet measured in the living world.

**Limit.** The words changed a choice, not a life. Needs, survival and reward were not its measures, and nothing the pawn keeps was changed. The three secondary readings are uncorrected for their number.

For a week, in the living world of nine pawns, a coin decided at each of 3,428 deliberations whether System 2 was shown what each option had brought this pawn before: 1,761 were shown it and 1,667 were not. It acted on an option that had come to nothing in 4.5 % against 8.0 %, a difference of −3.5 points (95 % interval −5.0 to −2.0). What was tested is the showing, and what improved is this choice. Lasting learning, the quality of a life and survival still wait for tests of their own. [Study](docs/research-library/studies/2026-12/own-tries.md)

### The same question, put to the quick mind

System 1 makes most of the decisions. It was told what its pawn did last, and not what came of it. So 92 kept moments of the living world, each with an act on offer that had just come to nothing, were put to it again, one thing changed at a time. With the last result written beside each option, such acts drew 9.9 of a hundred points of its preference, against 25.1 without it, and less in all eight pawns. With the pawn's own goal hidden instead, empty acts lost ground, and so did useful ones that suited the goal, so goals are left as they are.

These are a model's answers to moments already lived, and no pawn acted on them. Since 24 December 2026 a coin decides, at each decision of the living world, whether System 1 is told. Whether fewer choices then come to nothing is being counted, and nothing is known of it yet. Whether a day goes better for it is another question again. [What was observed](docs/research-library/studies/2026-12/after-an-empty-act.md) · [Results](docs/research-library/studies/2026-12/the-result-in-the-request.md) · [Goals](docs/research-library/studies/2026-12/the-goal-and-the-empty-act.md)

### A practice came to be held by most

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/research-library/figures/how-sowing-spread.dark.svg">
  <img alt="Lines rising in steps over time, one for each pawn. Darian rises first, to about 60 in two days, and then hardly at all. Elena begins on 6 November, reaches about 150 within two days and ends at 468. Thordak ends at 291, Aelindra at 237, Sylvaren at 140, Vaelith at 128, Morgath at 117, Darian at 76, Grukha at 43 and Dungar at 3. The world stands still from 17 November to 4 December." src="./docs/research-library/figures/how-sowing-spread.light.svg" width="720">
</picture>

**Reading.** Darian sowed the first patch on record. Two days later, hours after a lesson from Aelindra, Elena began, and she became the greatest sower. All nine living pawns have sown.

**Limit.** A patch that came and went between two copies is missing. The order of first sowings is not a chain of teaching: only Elena’s lesson is on record, and any of them may have come to it by its own hands.

Some pawns found sowing alone, some watched it, some were taught it, and all lived on one land. The record can say who knew it when. It cannot say that one spread it, and nobody's version is known to have got better on its way. [Case](docs/research-library/cases/how-sowing-spread.md)

### What learning looks like from outside

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/research-library/figures/learning-by-age.dark.svg">
  <img alt="Three line charts over age from 3 to 511 game days. Reward per outcome falls from 0.17 to 0.03. Absolute error of the expectation falls from 0.074 to 0.025. The share of the variation of rewards that expectations explain rises from 0.18 to a peak of 0.44 at 31 to 63 days, and falls to 0.06 at the oldest ages." src="./docs/research-library/figures/learning-by-age.light.svg" width="720">
</picture>

**Reading.** The error of what a pawn expected fell to a third of its early size. Much of that fall belongs to the rewards, which shrank by more: measured against how much rewards vary, expectations were best between 31 and 63 game days of age and at the oldest ages were hardly better than a constant guess.

**Limit.** A falling error alone is no proof of learning. The rules, the models and the reward’s own counts changed during these lives, and no pawn lived without learning to compare with.

### What did not work

- **Deliberation has shown no measurable gain in what choices bring.** In another randomized comparison inside the living world, decisions thought over by System 2 did no better than those left to System 1: a difference of −0.0065 ± 0.0208 in reward per game hour, on 2,253 and 2,381 decisions. That is no proof that the two are equal. [Study](docs/research-library/studies/2026-12/worth-of-thought.md)
- **A change to curiosity did harm.** Moving the bonus for novelty from learned values to the moment of choice reduced the different results a pawn came to know from 43.3 to 38.8, in six seeds run both ways. It was kept off. [Study](docs/research-library/studies/2026-12/novelty-at-the-choice.md)
- **Minds rarely find a change to themselves that passes their own test.** Of 205 proposed changes one had been adopted by 22 December, and that one is not known to help. [Study](docs/research-library/studies/2026-12/dreams-and-harness-revision.md)
- **The experiment that was to ask whether learning makes a life better failed its calibration,** and was not run. [Study](docs/research-library/studies/2026-11/first-experiment-calibration.md)

[Negative and unsettled results](docs/research-library/studies/negative-results.md) and [corrections](docs/research-library/studies/corrections.md) have pages of their own.

### Life did not get worse

A change of the world or its minds is compared with a fixed baseline in three short offline worlds. This is the comparison of 22 December 2026:

| Mean over 3 seeds | Baseline, 27 Oct 2026 | 22 Dec 2026 |
| --- | ---: | ---: |
| Survival, share alive (0 to 1) | 1.00 | 1.00 |
| Hunger satisfied (0 to 100) | 95.0 | 97.1 |
| Thirst satisfied (0 to 100) | 92.4 | 95.9 |
| Shelter (0 to 100) | 83.2 | 94.8 |
| Health (0 to 100) | 96.7 | 99.0 |
| Energy (0 to 100) | 80.5 | 81.8 |
| Company (0 to 100) | 75.0 | 82.1 |

<sub>Higher is better. Three seeds; 6 pawns; 24 game hours each; simple stand-in minds, no language model.</sub>

The table shows no large regression, and nothing more. Three short worlds with an easy food supply say little about resilience, and since no language model took part they say nothing about intelligence or adaptation. [Measurements](docs/introduction/measurements.md) has the methods and the uncertainty.

## Among each other

Pawns speak in sentences, and underneath each sentence is an act of speech: a greeting, a question, a warning, an offer, a promise, a lesson, a lie. Speech is sound, so bystanders overhear it and distant ones do not. What one pawn tells another becomes hearsay in the listener's mind, weaker than sight and tied to whoever said it. If the listener's own eyes later contradict it, the speaker loses trust.

<p align="center">
  <img src="docs/assets/demonstrations/blow-and-reaction.gif" alt="One pawn swings an axe at another. The struck pawn flashes red on the same frame the weapon lands." width="62%">
</p>

<p align="center"><sub><b>A blow and its effect,</b> on one frame. A <i>controlled scene</i> with no mind involved. In the living world a blow interrupts what its victim was doing or thinking, unless it is already fleeing. What to do about it is the victim's own decision.</sub></p>

Pawns have traded, given food (at times to one who was sick), taught skills, lied and quarrelled. They have formed no lasting groups, no shared customs and nothing that could be called an institution.

## Watching without touching

<table>
  <tr>
    <td width="50%"><a href="docs/assets/screenshots/interface-pawn-panel.webp"><img src="docs/assets/screenshots/interface-pawn-panel.webp" alt="The world view with a pawn selected and its needs, act and belongings in a side panel." width="100%"></a></td>
    <td width="50%"><a href="docs/assets/screenshots/mind-beliefs.webp"><img src="docs/assets/screenshots/mind-beliefs.webp" alt="A pawn's beliefs, each with its place, source, current strength and evidence for and against." width="100%"></a></td>
  </tr>
  <tr>
    <td><sub><b>The world view.</b> Follow a pawn and see its body, current act and belongings. <i>Living world.</i></sub></td>
    <td><sub><b>A mind, opened.</b> What one pawn believes, where it learned it, and how strongly it still holds it. <i>Copy.</i></sub></td>
  </tr>
</table>

Everything the observer sees and counts is read from the record. None of it ever reaches a pawn.

## Limitations

- **One benefit of experience has been shown, and it is a benefit to a choice.** No mechanism of learning has been shown to better a life against a control. Several have been tested and showed nothing measurable.
- **Knowledge is rarely conditional.** A pawn can learn that an act often fails without learning when.
- **Causes are not reported.** When an act comes to nothing, a pawn must work out why, and reflections are sometimes confidently wrong.
- **Minds are not yet fully confined to what their bodies perceive.** Walks are planned over ground the walker has not seen, and imagination runs on the world's own laws. Four more such gaps were closed between 22 and 24 December 2026: one who gives something, or says something, learns what the other's face or answer shows and no longer how much its regard really changed; one who strikes another no longer learns how much regard the blow cost it; [who struck](docs/research-library/studies/2026-12/who-struck-it.md) is now known only to a victim that made them out; and [one who watches another at work](docs/research-library/studies/2026-12/what-an-onlooker-sees.md) learns only from what its own eyes had of the act.
- **A lethal fear cannot be unlearned,** even when it is mistaken.
- **One long-running world is one sample.** Nine pawns who share it are not nine independent observations.
- **Offline worlds use very simple minds.** They test physics and stability, and say little about minds driven by models.
- **Behaviour depends on the models used.** Results with one do not carry over to another.
- **A page shows how a conclusion follows from its numbers.** It gives counts, shares and intervals, and not the record they were read from. [How the numbers were checked](docs/research-library/methods/how-the-numbers-were-checked.md) says what was verified before publication, and what a reader can check.

A distinction we try to keep in every document: *implemented* does not mean *working*, *working* does not mean *helpful*, *helpful* does not mean *learned*, and *learned* does not mean *emergent*.

## Read on

| If you want | Go to |
| --- | --- |
| a question followed to its evidence | [Topics](docs/research-library/topics/README.md) |
| every published study, newest first | [Studies](docs/research-library/studies/README.md) |
| what failed or stayed open | [Negative and unsettled results](docs/research-library/studies/negative-results.md) |
| all figures | [Figures](docs/research-library/figures/README.md) |
| a story from the living world | [Cases](docs/research-library/cases/README.md) |
| the state of the evidence as one document | [Scientific Research Compendium](docs/research-library/compendium/v3/README.md), also as a [PDF](docs/research-library/compendium/v3/TinyMinds-Scientific-Research-Compendium-v3-Public-Edition.pdf) |
| where the ideas come from | [Research guide](docs/introduction/research-guide.md) |

## References and acknowledgements

The design draws on, among others:

- J. S. Park et al., *Generative Agents: Interactive Simulacra of Human Behavior*, UIST 2023. [doi](https://doi.org/10.1145/3586183.3606763)
- J. R. Anderson et al., *An Integrated Theory of the Mind*, Psychological Review, 2004. [doi](https://doi.org/10.1037/0033-295X.111.4.1036)
- M. Keramati and B. Gutkin, *Homeostatic reinforcement learning*, eLife, 2014. [doi](https://doi.org/10.7554/eLife.04811)
- N. D. Daw, Y. Niv and P. Dayan, *Uncertainty-based competition between prefrontal and dorsolateral striatal systems*, Nature Neuroscience, 2005. [doi](https://doi.org/10.1038/nn1560)
- G. Wang et al., *Voyager: An Open-Ended Embodied Agent with Large Language Models*, 2023. [arXiv](https://arxiv.org/abs/2305.16291)

These are sources of ideas. The implementation differs from each, and the [research guide](docs/introduction/research-guide.md) says how.

World art was generated with [PixelLab](https://www.pixellab.ai). The wordmark is drawn from [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) (SIL Open Font License 1.1).

## Citation and rights

There is no associated paper or DOI yet. To cite this work:

> Bilal Sedef. *TinyMinds — Artificial Life Research*. 2026. https://github.com/bilalsedeff/tinyminds-research

For a statement of the evidence, cite the edition of the [compendium](docs/research-library/compendium/README.md) and its date.

**Reuse.** You may reuse original TinyMinds text, figures and images with credit to Bilal Sedef / TinyMinds and a link to the source. This holds for every edition of the compendium as well.

Third-party material remains subject to its own terms. That is the works named in the references and in the research guide, and the fonts. The world art was generated with PixelLab, whose [terms](https://www.pixellab.ai/termsofservice) leave the pictures to their author and do not allow them to be used to train other models without PixelLab's permission.
