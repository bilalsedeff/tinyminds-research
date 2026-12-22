# Questions

[The project](#the-project) · [The pawns](#the-pawns) · [Models and learning](#models-and-learning) · [The world](#the-world) · [Research](#research)

## The project

### What is TinyMinds, in one sentence?
A simulated world in which a few autonomous characters live by their own decisions and learn from what happens to them. It is a research project and an experiment in artificial life.

### Is it a game?
It is an artificial life simulation with a world you can watch. There are no player commands and no victory conditions. It is also a research platform, and the two belong together: a world worth watching is one where something can happen that nobody wrote.

### What is it for?
To study what an agent can learn from its own experience when the world pushes back. Language models know a great deal already, so the interesting part is what a pawn comes to know that its model did not tell it.

### Has anything emerged?
Some things nobody planned as events have happened: shelters, trades, lies, lessons, feuds. We supplied the building blocks for all of them. Lasting groups, customs and institutions have not appeared.

### Is it finished?
No. The world runs and its main mechanisms are built. Most have not been shown to help, and the research is ongoing.

### How is it different from Generative Agents?
[That work](https://doi.org/10.1145/3586183.3606763) showed that language model agents with memory and reflection can behave believably in a small town. TinyMinds shares the starting point. It adds bodies and physical law, knowledge with sources that can be wrong, and learning outside the model that can be measured apart from it.

## The pawns

### What exactly is a pawn?
A body in the world, a set of senses, and a mind made of models, rules and its own stored experience. It is not one language model playing a character.

### Do pawns know they are in a simulation?
Nothing tells them. What they are told contains no identifiers, coordinates or game terms, and a test checks this. The models behind them have read about simulations, so we cannot say what they would conclude.

### What does a pawn know at birth?
It has a name, a personality, a short origin story, and the innate acts. It understands our words for common things, such as "oak" or "wheat". It does not know where anything is, who anyone is, or what most acts will do.

### Do pawns ever know more than they could have seen?
In a few known cases, yes. Someone who strikes another learns from how much regard the blow really cost, which it cannot see. Walks are planned over ground the walker has not seen. We count these as gaps between our principle and today's world, and list them under [limitations](../../README.md#limitations). Two were closed on 22 December 2026. A pawn struck by someone it could not make out used to regard that attacker less all the same. Now it knows only that it was struck. And someone who watched another at work used to learn more than its eyes had given it. Now it learns only from what they did.

### Can they unlearn a fear?
An ordinary one, yes: each safe experience, their own or watched, weakens it. A fear marked lethal keeps blocking the act for good, even if it is mistaken.

### Can pawns be wrong?
Yes, often. They hold outdated beliefs, trust false claims and draw wrong lessons. [One case](../../README.md#a-moment-in-the-world) is told on the front page. Being able to be wrong is a precondition for learning.

### Can they lie?
Yes. A lie states the opposite of what the speaker believes. A listener who later sees the truth trusts that speaker less.

### Can they die? Are they replaced?
They can starve, freeze, sicken or be killed, and death is permanent. Nobody is born and nobody is replaced, so the world could end empty. One pawn, Borin, [starved in November](../research-library/cases/the-death-of-borin.md).

### Do they have feelings?
They have a numerical mood that shifts with events and affects choices. That is a mechanism in a program. We make no claim that anything is felt.

### Are the pawns really different from each other?
They start with different personalities, and their histories diverge from there. A pawn [resembles itself across days](../research-library/studies/2026-12/individuality-of-choice.md) more than it resembles others, but this has not been separated from the effect of where each one lives.

## Models and learning

### Does every pawn have its own model?
No. All share the same models. Their memories, beliefs, values, skills and settings are their own.

### Are the models being trained?
No. Weights never change. What a pawn learns is stored around the models and shapes what they are shown and how their answers are used.

### What are System 1 and System 2?
System 1 is a fast model that returns typed judgements and no text. System 2 is a language model used for harder choices, speech and reflection. The names come from psychology, and we do not claim they match human minds.

### How much is the language model, and how much is written beforehand?
Most acts involve no model at the moment they happen. In a November sample, 49 % ran with no model call and System 2 was asked for 14 %. When a new choice is made, System 1's preference usually weighs more than learned values.

### Do pawns get better with experience?
In one respect, measurably. When System 2 was shown what each option had brought its pawn before, it chose less often what had come to nothing: 4.5 % of decisions against 8.0 % ([study](../research-library/studies/2026-12/own-tries.md)). Forecasts of what an act will come to are better where learning goes on than where it was frozen ([study](../research-library/studies/2026-12/learned-outcome-model.md)), and no decision reads them yet. Nothing learned has been shown to make a life longer or better than a control's. See [Measurements](./measurements.md).

### What happens when they sleep?
Memories are condensed, repeated results may become skills, and a possible change to the mind's settings is tried on remembered moments. Nearly all such changes are rejected.

## The world

### How big is it?
2,048 by 2,048 metres, with a tile for each metre.

### How fast does time pass?
A game day takes four real hours. A year is 28 real days. Bodies and walks move in real time.

### Is the world scripted?
The physics is written by us, and so are the innate acts and the needs of the body. There are no quests, professions, prices or planned events.

### Why do pawns build such small shelters?
A roof needs walls on three sides, and the fourth has to stay open because there are no doors yet. What stands is a nook just big enough to sleep in.

### Has the world run without a gap since it began?
No. It began on 29 October 2026 and did not run on every day. It was paused from 17 November to 4 December. Figures over time draw a gap as a gap. Nobody steers the pawns while it runs.

## Research

### Is there a paper?
No. There is a [compendium](../research-library/compendium/README.md) that sets out the state of the evidence, and a page for each published study.

### Can I run TinyMinds or see its code?
No. The simulation and its records are private. This repository holds the research about it.

### Can I check a result?
In part. The aggregated numbers of a study are on its page, so its shares, differences and readings can be followed. The records behind them are not published. [How the numbers were checked](../research-library/methods/how-the-numbers-were-checked.md) says what was verified and how far that goes.

### Is every study here?
No. Studies of how the project is run are left out, and so are details of the program. What was left out changes no finding that is shown here.

### Why publish results that show nothing?
Because the alternative is to let readers assume that what is built also helps. We would rather know which parts carry their weight.

### May I use the texts and pictures?
No licence has been chosen, so no permission is granted beyond the law and GitHub's terms. Ask the author.
