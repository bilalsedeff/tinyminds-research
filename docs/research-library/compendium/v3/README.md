# TinyMinds: Scientific Research Compendium (December 2026)

*Autonomous language-model agents, learning harnesses and emergent social behaviour in an unattended simulated world*

**Bilal Sedef**

Version 3, Public Edition. Published on 22 December 2026. It covers the records of the project up to 22 December 2026, 09:05 UTC. It is a reference on the state of the project. It is not a paper submitted for review, and nobody outside the project has reviewed it.

[PDF](./TinyMinds-Scientific-Research-Compendium-v3-Public-Edition.pdf) · [Research Library](../../README.md) · [Editions](../README.md)

## About this edition

This edition is made from a fuller Version 3 that is kept with the project. The questions, results, uncertainties and limits are those of the fuller edition, with the same scope date.

**Left out.** The pseudocode and the formulas of the program, the versions of the program that a study ran on, seven studies of how the project is run and what it costs, and two measures of cost within other studies. A comparison with an earlier edition that was not published is shortened to the readings that moved. None of this changes a finding.

**Corrected.** The comparison of a learned table of outcomes with its frozen copy is told in bits of surprise, 1.273 against 0.198, and no longer as a multiple. The study of what System 2 is told says now how its shares and its interval were reckoned. What was recorded after the scope date is in the library and not here.

## Abstract

TinyMinds is a simulated world that is meant to run for months without human intervention. Each inhabitant is an autonomous agent with a body, senses, a memory and a mind that learns from what its own acts bring. The long-term aim is a world in which agents learn from experience, improve their own way of deciding, and come to social behaviour and culture that nobody scripted. This compendium states how far the evidence reaches toward that aim. It gathers 90 studies made between October and December 2026: offline experiments, randomized trials inside the living world, replays of recorded decisions, and observations of one world with nine agents.

Three results stand out. When the deliberating model was shown what each option had brought its agent before, the share of deliberations that ended in an act known to be futile fell from 8.0 to 4.5 percent, in a randomized trial over nine agents. A table of outcomes learned from an agent’s own acts foretold its next acts with 0.198 bits of surprise an act while it went on learning, and with 1.273 bits once frozen. And 95 percent of the beliefs about places that agents held in November were true when read against the engine.

The negative results weigh as much. Deliberation as such brought no measurable gain in return over 4,634 randomized decisions. Of 205 changes that minds proposed to their own settings, one was adopted, and no improvement has been demonstrated. No learning mechanism has been shown to better a life against a control. The experiment that was to test this failed its calibration and was not run. Practices came to be held by many agents, some by watching and some by teaching, but none was seen to improve on its way. The evidence supports the claim that the mechanisms work. It does not support the claims that what is learned is adaptive in general, that it transfers, or that a culture has emerged.

**Keywords:** generative agents, artificial life, emergence, homeostatic reinforcement learning, reward misspecification, micro-randomized trials, negative results

## 1. Aim and research questions

The project belongs to the tradition of artificial life and generative agent-based modeling. In work on generative agents, observed social behaviour may rest on what the language model already knows of human society. Here the judgement of a language model is combined with numerical learning from the consequences of embodied action, so that the two sources can in principle be told apart.

The working question is unchanged since November: whether persistent, embodied language-model agents can acquire useful knowledge and social behaviour under reward misspecification, imperfect observation and limited evaluation of themselves. It is divided here into six questions, and Section 5 answers each as far as the evidence allows.

1. Does an agent come to foresee what its acts will bring?
2. Does slow, deliberate thought improve what an agent does?
3. Is what an agent remembers and believes true, and does it matter to its choices?
4. Does the reward lead agents to useful behaviour?
5. Can an agent improve its own way of deciding?
6. Does anything pass between agents, and does it last or grow?

## 2. Architecture

The world is a square of 2,048 metres a side, with one tile to the metre. It is driven by events and has no global clock tick. Materials have physical properties in SI units, and one body of laws applies to all of them. Ten agents entered the present world on 29 October 2026, and nine are alive. A small typed judgement model, Jev 1.13, serves as System 1. A text model that runs locally, Qwen 3.5 with nine billion parameters since 7 November and four billion before, serves as System 2.

Each agent runs a loop of its own. It perceives in words, the options that are physically possible and known to it are listed, System 1 states a preference over them, and a policy combines that preference with the values the agent has learned and with what its imagination foresees. Where a decision deserves it, System 2 chooses among the same options instead. The engine alone decides what then happens and reports it back. The agent learns from the report, and in sleep it consolidates memories, forms skills from what repeatedly worked, and tests changes to its own settings against remembered moments.

**Table 1. What each layer gives, what it leaves to the agent, and how it relates to the literature.**

| Layer | What is given | What is left to the agent | Relation to the literature |
| --- | --- | --- | --- |
| World | Laws of matter, a small set of innate verbs, growth, rot, weather and seasons | What to try on what | Implements discrete-event simulation. Inspired by agent-based modeling and affordances |
| Perception | What light, sound, smell and distance let through, in words at three levels of detail | What to look at more closely | Implements shadowcasting, Beer-Lambert attenuation, Johnson’s criteria, maximal marginal relevance |
| Decision | The options, the policy’s formula, reflexes at a critical need when no mind answers | The choice | Implements a softmax policy. Approximates Thompson sampling and the value of computation. Inspired by dual-process theory and BDI |
| Learning | The reward, the update rules | Values, the worth of goods, food aversions | Implements homeostatic drive reduction, a Kalman-style filter, count-based novelty. Approximates potential-based shaping and difference rewards |
| Memory and belief | How memories fade and return, how evidence is counted | Which episodes, conclusions and beliefs it holds | Implements ACT-R activation and the evidence mapping of subjective logic. Inspired by complementary learning systems |
| Skill and foresight | The language of skills, their checks, imagination by the world’s laws | Which skills it forms, keeps or lets go | Implements engine-based simulation. Inspired by program induction and library learning |
| Body | Energy, heat, sleep, sickness, load | How it feeds, rests and shelters | Implements a heat balance and Rescorla-Wagner learning. Approximates the two-process model of sleep |
| Society | Typed speech acts, an offer protocol, a ledger of promises | With whom, when and what it tells, trades, promises or teaches | Implements typed acts and the ledger. Inspired by speech act theory and indirect reciprocity |
| Self-revision | Settings held as data, a paired test in dreams, a guard in waking life | Which changes it proposes | Implements a paired lower bound and one-sided CUSUM. Inspired by meta-learning and reflective prompt evolution |
| Character | Six traits that move at night by what sets an agent apart | What it does | Approximates learned helplessness. Inspired by the TESSERA framework |

A component *implements* a method when it uses the method’s own formula, *approximates* it when it uses a simpler form, and is *inspired by* it when the relation is conceptual. Appendix A lists them.

## 3. What is given and what is observed

Money, recipes, professions, norms and institutions are defined nowhere. The *means* of social action are: a line of speech is a typed act, an offer follows a protocol, and the engine keeps a ledger of promises. That agents trade is therefore no emergence. With whom, when and to what end they do is an observation.

Four further sources of behaviour are given at birth and are not learned:

- **The prior of the language models.** System 1 is asked for a preference before anything has been learned, and most choices still follow it. When the learned worth of acts was taken out of 18,770 recorded decisions, the probabilities of their options moved by 0.016 on average (total variation distance).
- **Reflexes and drives.** Drinking, eating and fleeing at a critical need are innate where no mind answers.
- **The laws inside imagination.** The engine’s own laws are used to picture the outcome of an act. This foresight is given and not learned.
- **The options.** An agent chooses among acts that are listed for it. Which are listed, and in which words, shapes what it can do.

A claim that something was *learned* must show that it did not come from these four.

## 4. Method of evidence

**Levels of claim.** *Implemented* means that the mechanism exists. *Working* means that in a running world it does what it was built to do. *Helpful* means a measurable benefit against a control. *Learned* means that the benefit came of experience, shown against a mind that did not learn from it. *Emergent* means that it arose between parts not built for it. No level follows from the one before.

**Instruments.** Eleven are in use (Appendix B). Offline worlds run on a virtual clock and repeat exactly for one version of the program and one seed. In them a deterministic rule stands in for System 1 and a template for System 2, so they cannot show what a language model’s thought is worth. In the living world, mechanisms of thought, notes and plans are assigned by a coin at each decision. Archived moments are replayed with different models, and the record is read for what it holds.

**The unit.** Whatever passes through shared land, shared resources or company has the *world* as its unit. Nine agents of one world are not nine independent replicates. Decisions are the unit only where each was assigned by a coin of its own, and they are then read by agent as well.

**Rules written beforehand.** Since 12 November 2026 a study states its primary measure, the difference worth acting on, its unit, its size and its rule before the first run. Most earlier studies did not and are treated as preliminary. Readings that nobody had planned are marked *after the fact*.

**Uncertainty.** Every interval in this document names its kind. Trials that are read repeatedly use an anytime-valid margin. Offline studies of October and early November paired their worlds by seed and are marked so. The correlation that would justify pairing was later measured at about 0.1, which is close to none.

**Traceability.** Each number of a study is stored with the sentence or the row that holds it in the project’s records. A program looks every one of them up again before an edition is made, and computes some of them anew. The records themselves are private.

## 5. Findings

### 5.1 Does an agent come to foresee what its acts will bring?

*It does, in the short run, for its next act. Whether that makes its life better is not shown.*

**By imagination, which is given.** In the living world the outcome that occurred was among the imagined ones in 96.45 percent of 119,382 acts of the hands. This is coverage. The laws in imagination are the engine’s own.

**By experience.** Since 8 December each agent keeps a table of what its own acts came to. Tested in order, so that each act was foretold before it was learned from, the table needed 0.579 bits an act where the base rate needed 2.806. A copy frozen on 10 December, five days before the acts it had to foretell, needed 1.273 bits an act for them, and the copy that went on learning 0.198. This is the project’s first comparison of a learner with its own frozen self. It concerns prediction alone. No decision reads the table yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/learning-on-or-frozen.dark.svg">
  <img alt="Horizontal bars of bits an act: 1.27 for cells frozen on 10 December, 1.24 on 11 December, 0.39 on 13 December, 0.26 on 15 December, and 0.20 for cells that learned on." src="./figures/learning-on-or-frozen.light.svg" width="720">
</picture>

**Reading.** Over the same later acts, cells that kept learning were surprised by 0.20 bits an act and cells frozen five days earlier by 1.27. Most of that gap had closed in cells frozen two days before.

**Limit.** What was frozen is an observer’s model, not a pawn. The comparison shows that recent experience carries information about later acts, not that any behaviour improved. The error at acts the frozen cells had never met does most of the work.

**Expectations of reward.** With age, the error of an agent’s expectation fell from 0.074 to 0.025 reward units. In the same span the rewards themselves shrank from 0.17 to 0.03, because newness wears off. Measured against how much rewards vary, expectations explained most between 31 and 63 game days of age, 0.44, and little at the oldest ages, 0.06. A falling error is therefore no proof of growing understanding.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/learning-by-age.dark.svg">
  <img alt="Three line charts over age from 3 to 511 game days. Reward per outcome falls from 0.17 to 0.03. Absolute error of the expectation falls from 0.074 to 0.025. The share of the variation of rewards that expectations explain rises from 0.18 to a peak of 0.44 at 31 to 63 days, and falls to 0.06 at the oldest ages." src="./figures/learning-by-age.light.svg" width="720">
</picture>

**Reading.** The error of what a pawn expected fell to a third of its early size. Much of that fall belongs to the rewards, which shrank by more: measured against how much rewards vary, expectations were best between 31 and 63 game days of age and at the oldest ages were hardly better than a constant guess.

**Limit.** A falling error alone is no proof of learning. The rules, the models and the reward’s own counts changed during these lives, and no pawn lived without learning to compare with.

**From foresight to return.** In paired offline worlds a change of the learning rule raised the share explained from −0.08 to 0.35. The return did not change (+0.003, 95 % half-width 0.004). Putting the forecast into the decision removed nearly all injuries offline, and futile acts rose in two worlds of three.

**What is missing is the condition.** Fire by friction needs dry air. Of 538 rubs in the rain none lit, and agents went on rubbing. Their tables count acts and hold no condition. A small learner that may ask for a condition finds it in the same record, and its surprise falls from 0.563 to 0.410 nats an act. It is an offline prototype.

### 5.2 Does slow thought improve what an agent does?

*Thought by itself has shown no gain. What it is told has.*

In decisions that deserved thought by the agent’s own bar, a coin gave some to System 2 and left the rest to instinct. On 2,253 and 2,381 decisions of the present System 2 the difference in return was −0.0065 reward units, with an anytime-valid 95 % half-width of 0.0208. Just below the bar it was −0.0141, half-width 0.0175. In danger too few moments have come to say anything.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/worth-of-thought.dark.svg">
  <img alt="Three charts of a difference over time with intervals that shrink. For decisions that deserved thought the last reading is −0.007 with an anytime margin of 0.021. Just below the bar it is −0.014 with a margin of 0.018. In danger it is −0.10 with a margin of 0.26. Every interval contains zero." src="./figures/worth-of-thought.light.svg" width="720">
</picture>

**Reading.** No benefit has been measured. The estimates have settled near zero as the record grew to more than four thousand decisions that deserved thought.

**Limit.** Each point holds all the decisions of the points before it, so these are not repeated experiments. The measure is the pawn’s own reward, not its welfare. No clear difference is not the same as no effect: the last interval still allows a small gain or loss.

From 11 to 18 December System 2 was told, for a random half of its deliberations, what each option had come to when this agent had tried it before. It then acted on a futile option in 4.5 percent of them against 8.0 percent without, a difference of −3.5 points with a 95 % interval from −5.0 to −2.0. The measure, the date of reading and the rule had been fixed beforehand. Since 19 December every deliberation is told. The effect is on a choice. Needs and survival were not measured.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/own-tries.dark.svg">
  <img alt="Four differences with 95 percent intervals, in percentage points. Acting on an option that had come to nothing: −3.5, from −5.0 to −2.0. A first step that came to nothing: −3.4, from −5.8 to −0.9. Acting on an option with a gain: +5.6, from +3.2 to +8.0. Acting elsewhere when the first choice leaned futile: +12.8, from +0.8 to +24.8." src="./figures/own-tries.light.svg" width="720">
</picture>

**Reading.** Yes, at the choice: shown its own record, System 2 chose less often what had come to nothing before. This is the clearest effect of any change yet measured in the living world.

**Limit.** The words changed a choice, not a life. Needs, survival and reward were not its measures, and nothing the pawn keeps was changed. The three secondary readings are uncorrected for their number.

Plans that System 2 names and the agent keeps come with fewer futile acts, and also with fewer goals completed and fewer recoveries. That is no evidence that planning helps.

### 5.3 Is what an agent remembers and believes true?

*Beliefs about places are mostly true. Conclusions written by the language model are mostly unproven, and they crowd out what was lived.*

Of the beliefs about places held on 17 November, 95 percent were true. Those held strongly were all true, and of those held weakly 29 percent. The count leaves out the beliefs that had been given up, and there lay a fault: 44 of 79 beliefs of water had been ended while the water still lay in its place. Agents had taken a failure to see for an absence, and had learned from it that water goes stale within about 228 game hours instead of 3,383. The rule now asks whether a look could have shown the thing at all. In four paired worlds the false endings fell from eleven to none.

What comes to mind when an agent decides is another matter. Conclusions of its own reflection made up 0.679 of the lines recalled, and lived episodes 0.039. A conclusion that is shown is often named, naming counts as practice, and practice keeps it alive. Even without practice a conclusion with support is kept for a median of 55 real days before it is the weakest of a full store, and an episode of an act for less than five real hours. Of 3,042 conclusions weighed against what followed, 592 were borne out, 847 showed no such effect, 170 were refuted, and the rest could not be settled from the agent’s own record.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/what-memory-keeps.dark.svg">
  <img alt="Three stacked bars. Held: own conclusions 43 percent, what was said 40, gists 6, lived episodes 11. Recalled: 68, 19, 6 and 4, with 3 no longer in the store. Cited: 81, 13, 1 and 1, with 5 no longer in the store." src="./figures/what-memory-keeps.light.svg" width="720">
</picture>

**Reading.** A pawn’s own conclusions are under half of what it holds and two thirds of what it recalls. Lived episodes are a tenth of the store and four in a hundred of the lines recalled.

**Limit.** The three shares have different denominators. That conclusions are recalled more does not show that they are truer or that they harm: a later test found no link between their share and what a decision brought.

Whether this costs the agents anything is not known. The share of such conclusions among a decision’s memories went with no measurable difference in what the decision brought, and no trial has withheld a memory.

### 5.4 Does the reward lead agents to useful behaviour?

*It pays mostly for newness, and this has a measurable cost in what agents come to value.*

In the outcomes of 13 to 21 November, 47 percent of all reward came for places and 36 percent for kinds of act not met often before, 14 percent for practice and 4 percent for the needs of the body. A fed body has little left to gain, so a small share for the needs is partly a sign of a mild world. A share of the reward is also not a share of the influence on choice.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/reward-is-mostly-novelty.dark.svg">
  <img alt="Three stacked bars. 11 November: needs 1 percent, practice 16, novelty 82. 15 November: 1, 15, 85. 21 November: 4, 14, 83." src="./figures/reward-is-mostly-novelty.light.svg" width="720">
</picture>

**Reading.** Four fifths of the reward was paid for what was new. The body’s needs, which the pawns must meet to live, brought 1 to 4 %.

**Limit.** Share of the reward is not share of the influence on a choice: a pawn that is well fed has little left to earn from its needs. A trial of novelty at the choice did not find fewer futile repeats.

The cost shows in the order of values. Between two acts tried about equally often, the stored value ranks the more reliable one higher in 84 percent of pairs. Where the reliable act is much the older one, it does so in 19 percent. Pay for newness fades with every try, and with it the standing of what works.

Two remedies were tried offline on six seeds each. Letting the pay for newness fall faster changed the share of futile repeats by −0.0004, with an interval of ±0.0169. Moving it from the learned value to the moment of choice changed it by +0.022, from −0.024 to +0.068, and agents came to know 4.5 fewer results. Neither was adopted. The reward stands as it was, and its faults are recorded.

The clearest case of a wrong reward is an early one. Until 29 October an act that came to nothing counted as practice, and grabbing at fish with bare hands was learned as the best of all acts. When it no longer counted, futile acts fell in all three worlds.

### 5.5 Can an agent improve its own way of deciding?

*The machinery runs and refuses noise. No improvement has been demonstrated.*

At night an agent may put forward one change to its own settings, either drifted by day or written by System 2, and try it against its present self on remembered moments. Of 205 changes judged by 22 December, 1 was adopted, on 4 November, under an estimator later found too noisy. The present estimator is several times steadier. On planted cases it never adopted a change that was none, nor one that did harm, and it found 3 of 18 real repairs. The changes put forward since are about a tenth of the margin they would have to clear.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/harness-revisions.dark.svg">
  <img alt="Above, cumulative counts of revisions by source reach 93 drifts, 98 proposals of System 2, 7 proven rules and 7 without a valid proposal. Below, a strip of lower bounds over time: widely scattered and mostly negative before 10 November, then clustered just below zero, with one kept revision above the margin on 4 November. The margin itself falls from 0.005 to 0.001 on 10 November." src="./figures/harness-revisions.light.svg" width="720">
</picture>

**Reading.** One revision in 205 was kept, on 4 November. Since the estimator was sharpened on 10 November no candidate has been sure of a gain the margin asks for.

**Limit.** This is the harness’s settings alone: skills, rules and memories are not judged here. That nothing passes may mean the candidates bring nothing or that a dream cannot see what they bring.

The daily drift carries little information. By simulation, at the effect sizes the record suggests, a night’s candidate is mostly chance, because the rule takes a drift for its length and not for its certainty.

Rules that agents write for themselves were on trial by a coin. Of 120 that could be judged none clearly helped and none clearly harmed.

Lives do make agents differ. The profile of an agent’s choices correlates at 0.30 with its own on other days and at −0.05 with those of others. Four readings in December gave 0.11 to 0.17 against about −0.03. Place, birth and experience are not yet told apart as the cause.

### 5.6 Does anything pass between agents, and does it last or grow?

*Practices come to be held by many, and last. None has been seen to grow.*

Of the 99 skills alive on 22 December, 46 percent had come from another agent, mostly by watching. Sowing began with Darian on 4 November. Aelindra took it up from watching and taught it to Elena, who has sown 468 of the 1,503 patches found. Fire by friction came to be held by seven agents in eight days without a lesson. A fear of taking burning things reached eight of nine, and only three burns lay behind it. All of them live on one land, and some found alone what others had before them. The record says who held a practice and when, and how each came by it as far as it was seen. It does not say that one agent’s practice caused all the others’.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/how-sowing-spread.dark.svg">
  <img alt="Lines rising in steps over time, one for each pawn. Darian rises first, to about 60 in two days, and then hardly at all. Elena begins on 6 November, reaches about 150 within two days and ends at 468. Thordak ends at 291, Aelindra at 237, Sylvaren at 140, Vaelith at 128, Morgath at 117, Darian at 76, Grukha at 43 and Dungar at 3. The world stands still from 17 November to 4 December." src="./figures/how-sowing-spread.light.svg" width="720">
</picture>

**Reading.** Darian sowed the first patch on record. Two days later, hours after a lesson from Aelindra, Elena began, and she became the greatest sower. All nine living pawns have sown.

**Limit.** A patch that came and went between two copies is missing. The order of first sowings is not a chain of teaching: only Elena’s lesson is on record, and any of them may have come to it by its own hands.

The limits are plain. In 54 of the first 67 skills taught in words the learner already had one of that name. Skills are nearly all one act long, so there is little to improve on the way. Nothing that spread is known to have got better, no word or rule of the agents’ own has appeared, and no group with a membership has formed. Promises of peace were kept 144 times and broken 9, and peace asks only that nothing be done. Promises of goods were kept 94 times and broken 225 times.

Work, too, is mostly not carried through to its use. Agents have raised 89 roofs. In the nights that can be read they slept under a roof of their own in 4 of 69. The act of building is paid at once. Nothing brings the comfort of a dry night three days later back to it.

### 5.7 Bodies, danger and the course of the living world

The world began on 29 October 2026 and did not run on every day since. Figures over time show a gap as a gap. One agent of ten has died. He was starving, held mushrooms of a kind that had sickened him, and in his last game day stood a median of 103 tiles from food he could safely gather. For the rest the land is rich: safe food lies a median of 6 tiles from where an agent decides, and hunger stood at its critical line about 4 percent of the time. Survival can therefore not serve as the measure of a mind here.

Since 22 December a blow ends whatever its victim’s mind was waiting for. In a controlled scene a thinking agent now takes 23 milliseconds to begin its answer, where it had taken 8,659.

## 6. Negative results and failed experiments

These are results. Each has shaped what the project does now.

1. **The first experiment was not run.** It was to ask whether kept experience helps a body in hardship. Six levels of scarcity were tried on 36 copies of worlds. The rule asked for a naive mind at stake for between 15 and 50 percent of its time. Four levels gave at most 0.108, and the next gave 0.774. None of the levels tried stood in the band, and nothing between them was tried.
2. **The food probe was not valid.** Of 72 lives, 6 met the conditions of the comparison when it was to begin.
3. **The test of known places tested the engine.** At 400 tiles the engine’s own search found a way for 2 agents of 6.
4. **Carried minds did not help.** In three studies no channel of knowledge brought to a new world showed a benefit. In one, agents with a carried mind drank 3.5 game hours later.
5. **A search for company drove agents apart.** Offline it raised meetings. In the living world one search in sixty-eight found anyone, and two agents walked away from all others, paid by newness for walking. It was withdrawn.
6. **One lucky base looked like four findings.** Every variant of new ground seemed to cost about eight to ten points of shelter. On new seeds the same ground gained 4.3, from −4.3 to +12.8.
7. **A skill proved itself by nothing.** System 2 wrote a skill whose proof of success was that nothing happened. It “succeeded” in 282 uses. All success rates of skills before 8 December are too high.
8. **Programs written by System 2 do not build.** Given a schema, all of 8 proposals were well formed and none worked when imagined. None of the 15 admitted to the living world is active today.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/first-experiment-calibration.dark.svg">
  <img alt="Six columns of six points against a shaded target band from 0.15 to 0.50. The four milder rungs have means between 0.03 and 0.11, below the band. The two poorest have means of 0.77 and 0.74 above it, with 14 and 20 deaths among 36 pawns." src="./figures/first-experiment-calibration.light.svg" width="720">
</picture>

**Reading.** No rung stood in the band. The worlds were either so mild that nothing was at stake or so poor that pawns died, so the experiment was not run.

**Limit.** The experiment asked whether kept experience helps a body. This was only its instrument’s calibration, so it says nothing about the answer. Its seeds are spent and none of its worlds will be read again.

## 7. Readings that moved

Repeated readings of one trial are cumulative: the later contains the earlier. Table 2 names the readings that moved between November and December 2026, and why. Statements that were withdrawn or narrowed are in Appendix L.

**Table 2. What was read in November, and what is known in December.**

| Matter | Read in November | Known in December | Why it moved |
| --- | --- | --- | --- |
| Foresight by imagination | The outcome was among those imagined in 97 to 99 percent of acts, in offline worlds | 96.45 percent in the living world | Another setting, and a far larger record: 119,382 acts |
| A learned model of outcomes | None existed | One is learned by every agent since 8 December and is tested against its frozen self. No decision reads it | Built and measured since |
| Thought where a decision deserved it | −0.014 ± 0.041 on 605 decisions a side | −0.0065 ± 0.0208 on 2,253 and 2,381 | More decisions of the same trial |
| Plans that are kept | No clear difference | Fewer futile acts, fewer goals completed, fewer recoveries | More windows of the same trial |
| Revisions of a mind | One of 136 adopted | One of 205 | The count went on |
| Beliefs of water | 44 of 79 wrongly ended | The rule for absence was changed on 6 December | A failure to see is no longer taken for absence |
| Choices like one’s own | 0.30 with one’s own other days, −0.05 with others’ | 0.11 to 0.17 against about −0.03 | New readings with other windows |
| Success of skills | 214 of 227 runs | Too high. A skill could count that nothing had happened as its proof | Repaired on 8 December |
| A search for company | Raises meetings offline | In the living world it led agents apart, and it was withdrawn | Read in the living world |

## 8. Where the long-term goals stand

**Table 3. The long-term goals on the levels of evidence, 22 December 2026.**

| Goal | Working | Shown to help | What would be the next evidence |
| --- | --- | --- | --- |
| Autonomous agents | Nine of ten alive, each acting on its own choices | Not tested. The land is mild | A world in which knowing pays |
| Learning from own experience | Values, beliefs, skills and tables of outcomes are learned, and learning on beats a frozen self in prediction | For a choice: the agent’s own tries, told to System 2. For a life: not shown | A frozen control in a world hard enough to matter |
| Learned world model | A table of outcomes for acts of the hands, calibrated but for its surest forecasts | Not tried in a decision | A trial in which a choice reads it |
| Generalization and transfer | The instrument carries eight channels of knowledge | No benefit in three studies | First tries in an unfamiliar world |
| Memory, belief and their revision | Beliefs are mostly true. Conclusions are weighed again since 16 December | Not shown | A trial that withholds what is recalled |
| Deliberation and metacognition | Thought is asked for and measured | None in return over 4,634 decisions | The moments in which it pays |
| Self-improving harness | The evaluator refuses noise and harm | No. One of 205 adopted | Candidates that carry a signal |
| Individuality | Choices are recognisable across days | Does not apply | Agents that swap places, or are born alike |
| Social transmission | Skills, fears and news pass and last | Not compared with an agent that was not taught | A method that the learner could not find alone |
| Culture and self-organizing societies | Not observed | Does not apply | A practice that improves over several hands, or a convention of the agents’ own |

The levels *learned* and *emergent* are not claimed for any goal. The nearest to *learned* is prediction by the agents’ own tables.

## 9. Threats to validity

1. **One world.** Most living evidence comes from one world with nine agents. It is one history and cannot be repeated.
2. **A changing world.** More than sixty recorded changes of the world and its minds were made within that history, and others before a record of them began on 11 November. A trend over weeks cannot be credited to learning alone.
3. **Offline stand-ins.** Offline worlds have a rule in place of System 1. What helps there may not help a language model, and the search for company is an example of it.
4. **Small numbers of worlds.** Differences of a few points in a need would take dozens of worlds an arm to see. Most studies had three to six. “No measurable difference” is then a statement about the study.
5. **Interference.** In the trials, a treated decision changes the moment in which the next is taken, for the same agent and for others.
6. **Prior knowledge.** What a language model brings has not been separated from what was learned, except in prediction.
7. **Measures that changed.** Reward, success of a skill, practice and success of an attack each changed their meaning once. Values before and after are not compared.
8. **Selection.** One agent died and is absent from every mean over the living.
9. **Many comparisons.** About a hundred intervals are reported. Some miss nought by chance.
10. **Judges with a stake.** The project’s own developers and their tools made the instruments, ran the studies and wrote this document. Numbers were checked against sources by a separate pass. Nobody outside has repeated them.

## 10. Open questions

- Can an agent come to hold a *condition*, such as rain, from its own record, and does it then act better?
- Would a choice that reads the learned table of outcomes be a better choice?
- What is a recalled memory worth to a decision?
- How can the benefit of an act that comes days later reach the act?
- Can a reward keep what works in place without losing curiosity?
- In which land does knowing pay, and by how much?
- What would let a practice improve as it passes from one agent to another?

These are questions and no plan.

## 11. Reproduction

Offline worlds repeat exactly for one version of the program and one seed. A changed line of the program can make another world of the same seed. The living world cannot be repeated. The program, its records and the requests to its models are private.

A reader can follow the numbers of a study from its design to its conclusion, and cannot repeat it. The library’s page on [how the numbers were checked](../../methods/how-the-numbers-were-checked.md) says what was verified and how far that goes. Appendix K says what it takes to see a difference at all.

## 12. Relation to current research problems

- **Prior or interaction?** Whether an observed convention comes from the model’s knowledge or from the agents’ dealings needs a controlled naming game. It is designed and not built.
- **Grounding.** In 28 of 124 memories a small model had furnished this world with roads, money and kin. Every line is now tied to what its speaker perceives, carries or was told.
- **Reward specification.** The reward pays for newness more than was intended, and its remedy is open.
- **Evaluation of agents that improve themselves.** The bound was found to lie in the power of the test and the size of the candidates, and not in the model.
- **When to think.** The rule in use has shown no gain, and the information given to thought has.
- **Validity of experiments with language-model agents.** Shared worlds, shared resources and nondeterminism make most natural comparisons weaker than they look.

## 13. Conclusion

The mechanisms are implemented, and they work. Agents foresee what their next acts will come to from what they have lived, hold mostly true beliefs about places, turn repeated success into skills, and learn some practices from one another. One change to what the deliberating model is told has measurably improved a choice.

What has not been shown is that this learning makes a life better, that it carries to another world, that a mind can improve its own way of deciding, or that anything passed on grows on its way. Several attempts to show it failed for reasons that are now understood. The land asks too little of a mind, a seed is no pair, and an agent’s record holds lessons its learners cannot yet read.

The long-term aim is unchanged. This edition is a reference for the state of the project in December 2026.

## Scientific sources

The sources are those on which the mechanisms and methods draw. They do not confirm the project’s findings. The bibliographic record of each entry with an identifier was looked up on 22 December 2026 at Crossref or arXiv. For the others no identifier was found. The check confirms that a work exists as cited. It does not mean that its text was read again.

### Artificial societies and language-model agents

- Epstein, J. M. and Axtell, R. (1996). Growing artificial societies: Social science from the bottom up. Brookings Institution Press. [doi:10.7551/mitpress/3374.001.0001](https://doi.org/10.7551/mitpress/3374.001.0001)
- Langton, C. G. (1989). Artificial life. In Artificial Life. Addison-Wesley.
- Park, J. S. et al. (2023). Generative agents: Interactive simulacra of human behavior. Proceedings of UIST 2023. [doi:10.1145/3586183.3606763](https://doi.org/10.1145/3586183.3606763)
- Altera.AL (2024). Project Sid: Many-agent simulations toward AI civilization. [arXiv:2411.00114](https://arxiv.org/abs/2411.00114)
- Wang, G. et al. (2023). Voyager: An open-ended embodied agent with large language models. [arXiv:2305.16291](https://arxiv.org/abs/2305.16291)

### Decision making, intention and the value of thought

- Kahneman, D. (2011). Thinking, fast and slow. Farrar, Straus and Giroux.
- Evans, J. St. B. T. and Stanovich, K. E. (2013). Dual-process theories of higher cognition. Perspect. Psychol. Sci., 8(3). [doi:10.1177/1745691612460685](https://doi.org/10.1177/1745691612460685)
- Bratman, M. E. (1987). Intention, plans, and practical reason. Harvard Univ. Press.
- Rao, A. S. and Georgeff, M. P. (1995). BDI agents: From theory to practice. Proceedings of ICMAS-95.
- Sutton, R. S., Precup, D. and Singh, S. (1999). Between MDPs and semi-MDPs. Artif. Intell., 112. [doi:10.1016/s0004-3702(99)00052-1](https://doi.org/10.1016/s0004-3702%2899%2900052-1)
- Thompson, W. R. (1933). On the likelihood that one unknown probability exceeds another in view of the evidence of two samples. Biometrika, 25. [doi:10.2307/2332286](https://doi.org/10.2307/2332286)
- Riquelme, C., Tucker, G. and Snoek, J. (2018). Deep Bayesian bandits showdown. Proceedings of ICLR 2018. [arXiv:1802.09127](https://arxiv.org/abs/1802.09127)
- Russell, S. and Wefald, E. (1991). Do the right thing: Studies in limited rationality. MIT Press.
- Lieder, F. and Griffiths, T. L. (2020). Resource-rational analysis. Behav. Brain Sci., 43. [doi:10.1017/S0140525X1900061X](https://doi.org/10.1017/S0140525X1900061X)
- Daw, N. D., Niv, Y. and Dayan, P. (2005). Uncertainty-based competition between prefrontal and dorsolateral striatal systems for behavioral control. Nat. Neurosci., 8. [doi:10.1038/nn1560](https://doi.org/10.1038/nn1560)

### Reward and value learning

- Sutton, R. S. and Barto, A. G. (2018). Reinforcement learning: An introduction (2nd ed.). MIT Press.
- Keramati, M. and Gutkin, B. (2014). Homeostatic reinforcement learning for integrating reward collection and physiological stability. eLife, 3. [doi:10.7554/elife.04811](https://doi.org/10.7554/elife.04811)
- Ng, A. Y., Harada, D. and Russell, S. (1999). Policy invariance under reward transformations: Theory and application to reward shaping. Proceedings of ICML 1999.
- Wolpert, D. H. and Tumer, K. (2001). Optimal payoff functions for members of collectives. Adv. Complex Syst., 4. [doi:10.1142/S0219525901000188](https://doi.org/10.1142/S0219525901000188)
- Kalman, R. E. (1960). A new approach to linear filtering and prediction problems. J. Basic Eng., 82. [doi:10.1115/1.3662552](https://doi.org/10.1115/1.3662552)
- Oudeyer, P.-Y. and Kaplan, F. (2007). What is intrinsic motivation? Front. Neurorobot., 1. [doi:10.3389/neuro.12.006.2007](https://doi.org/10.3389/neuro.12.006.2007)
- Schweighofer, N. and Doya, K. (2003). Meta-learning in reinforcement learning. Neural Netw., 16. [doi:10.1016/s0893-6080(02)00228-9](https://doi.org/10.1016/s0893-6080%2802%2900228-9)

### Memory and belief

- Anderson, J. R. et al. (2004). An integrated theory of the mind. Psychol. Rev., 111. [doi:10.1037/0033-295x.111.4.1036](https://doi.org/10.1037/0033-295x.111.4.1036)
- Pavlik, P. I. and Anderson, J. R. (2005). Practice and forgetting effects on vocabulary memory: An activation-based model of the spacing effect. Cogn. Sci., 29. [doi:10.1207/s15516709cog0000_14](https://doi.org/10.1207/s15516709cog0000_14)
- Tulving, E. and Thomson, D. M. (1973). Encoding specificity and retrieval processes in episodic memory. Psychol. Rev., 80. [doi:10.1037/h0020071](https://doi.org/10.1037/h0020071)
- McClelland, J. L. et al. (1995). Why there are complementary learning systems in the hippocampus and neocortex. Psychol. Rev., 102. [doi:10.1037/0033-295X.102.3.419](https://doi.org/10.1037/0033-295X.102.3.419)
- Jøsang, A. (2016). Subjective logic: A formalism for reasoning under uncertainty. Springer. [doi:10.1007/978-3-319-42337-1](https://doi.org/10.1007/978-3-319-42337-1)
- Johnson, M. K., Hashtroudi, S. and Lindsay, D. S. (1993). Source monitoring. Psychol. Bull., 114. [doi:10.1037/0033-2909.114.1.3](https://doi.org/10.1037/0033-2909.114.1.3)

### Skills, foresight and the self-improving mind

- Ellis, K. et al. (2021). DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning. Proceedings of PLDI 2021. [doi:10.1145/3453483.3454080](https://doi.org/10.1145/3453483.3454080)
- Shinn, N. et al. (2023). Reflexion: Language agents with verbal reinforcement learning. Adv. Neural Inf. Process. Syst., 36. [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)
- Agrawal, L. A. et al. (2026). GEPA: Reflective prompt evolution can outperform reinforcement learning. Proceedings of ICLR 2026. [arXiv:2507.19457](https://arxiv.org/abs/2507.19457)
- Zhang, Q. et al. (2025). Agentic context engineering: Evolving contexts for self-improving language models. [arXiv:2510.04618](https://arxiv.org/abs/2510.04618)
- Zhang, J. et al. (2025). Darwin Gödel Machine: Open-ended evolution of self-improving agents. [arXiv:2505.22954](https://arxiv.org/abs/2505.22954)
- Rescorla, R. A. and Wagner, A. R. (1972). A theory of Pavlovian conditioning. In Classical conditioning II. Appleton-Century-Crofts.
- Pearce, J. M. and Hall, G. (1980). A model for Pavlovian learning. Psychol. Rev., 87. [doi:10.1037/0033-295X.87.6.532](https://doi.org/10.1037/0033-295X.87.6.532)
- Page, E. S. (1954). Continuous inspection schemes. Biometrika, 41. [doi:10.2307/2333009](https://doi.org/10.2307/2333009)
- Witten, I. H. and Bell, T. C. (1991). The zero-frequency problem: Estimating the probabilities of novel events in adaptive text compression. IEEE Trans. Inf. Theory, 37. [doi:10.1109/18.87000](https://doi.org/10.1109/18.87000)

### Perception, language and grounding

- Gibson, J. J. (1979). The ecological approach to visual perception. Houghton Mifflin.
- Johnson, J. (1958). Analysis of image forming systems. Proceedings of the Image Intensifier Symposium.
- Harnad, S. (1990). The symbol grounding problem. Physica D, 42. [doi:10.1016/0167-2789(90)90087-6](https://doi.org/10.1016/0167-2789%2890%2990087-6)
- Austin, J. L. (1962). How to do things with words. Clarendon Press.
- Searle, J. R. (1969). Speech acts. Cambridge Univ. Press. [doi:10.1017/CBO9781139173438](https://doi.org/10.1017/CBO9781139173438)
- Grice, H. P. (1975). Logic and conversation. In Syntax and Semantics 3. Academic Press. [doi:10.1163/9789004368811_003](https://doi.org/10.1163/9789004368811_003)
- Sacks, H., Schegloff, E. A. and Jefferson, G. (1974). A simplest systematics for the organization of turn-taking for conversation. Language, 50. [doi:10.2307/412243](https://doi.org/10.2307/412243)
- Roberts, C. (2012). Information structure in discourse. Semant. Pragmat., 5. [doi:10.3765/sp.5.6](https://doi.org/10.3765/sp.5.6)

### Body and ecology

- Borbély, A. A. (1982). A two process model of sleep regulation. Hum. Neurobiol., 1.
- Pontzer, H. et al. (2012). Hunter-gatherer energetics and human obesity. PLoS ONE, 7. [doi:10.1371/journal.pone.0040503](https://doi.org/10.1371/journal.pone.0040503)
- Garcia, J. and Koelling, R. A. (1966). Relation of cue to consequence in avoidance learning. Psychon. Sci., 4. [doi:10.3758/bf03342209](https://doi.org/10.3758/bf03342209)
- Kalat, J. W. and Rozin, P. (1973). “Learned safety” as a mechanism in long-delay taste-aversion learning in rats. J. Comp. Physiol. Psychol., 83. [doi:10.1037/h0034424](https://doi.org/10.1037/h0034424)
- Charnov, E. L. (1976). Optimal foraging, the marginal value theorem. Theor. Popul. Biol., 9. [doi:10.1016/0040-5809(76)90040-x](https://doi.org/10.1016/0040-5809%2876%2990040-x)
- Dunlap, A. S. and Stephens, D. W. (2009). Components of change in the evolution of learning and unlearned preference. Proc. R. Soc. B, 276. [doi:10.1098/rspb.2009.0602](https://doi.org/10.1098/rspb.2009.0602)

### Society, culture and character

- Tomasello, M. (1999). The cultural origins of human cognition. Harvard Univ. Press. [doi:10.2307/j.ctvjsf4jc](https://doi.org/10.2307/j.ctvjsf4jc)
- Boyd, R. and Richerson, P. J. (1985). Culture and the evolutionary process. Univ. of Chicago Press.
- Lewis, H. M. and Laland, K. N. (2012). Transmission fidelity is the key to the build-up of cumulative culture. Phil. Trans. R. Soc. B, 367. [doi:10.1098/rstb.2012.0119](https://doi.org/10.1098/rstb.2012.0119)
- Olsson, A. and Phelps, E. A. (2007). Social learning of fear. Nat. Neurosci., 10. [doi:10.1038/nn1968](https://doi.org/10.1038/nn1968)
- Steels, L. (1995). A self-organizing spatial vocabulary. Artificial Life, 2. [doi:10.1162/artl.1995.2.319](https://doi.org/10.1162/artl.1995.2.319)
- Centola, D. and Baronchelli, A. (2015). The spontaneous emergence of conventions. Proc. Natl. Acad. Sci., 112. [doi:10.1073/pnas.1418838112](https://doi.org/10.1073/pnas.1418838112)
- Nowak, M. A. and Sigmund, K. (2005). Evolution of indirect reciprocity. Nature, 437. [doi:10.1038/nature04131](https://doi.org/10.1038/nature04131)
- Wrzus, C. and Roberts, B. W. (2017). Processes of personality development in adulthood: The TESSERA framework. Pers. Soc. Psychol. Rev., 21. [doi:10.1177/1088868316652279](https://doi.org/10.1177/1088868316652279)
- Shoda, Y., Mischel, W. and Wright, J. C. (1994). Intraindividual stability in the organization and patterning of behavior. J. Pers. Soc. Psychol., 67. [doi:10.1037/0022-3514.67.4.674](https://doi.org/10.1037/0022-3514.67.4.674)
- Morris, I. (2013). The measure of civilization. Princeton Univ. Press. [doi:10.2307/j.ctt1r2fj0](https://doi.org/10.2307/j.ctt1r2fj0)

### Experimental design and statistical inference

- Klasnja, P. et al. (2015). Microrandomized trials: An experimental design for developing just-in-time adaptive interventions. Health Psychol., 34. [doi:10.1037/hea0000305](https://doi.org/10.1037/hea0000305)
- Boruvka, A. et al. (2018). Assessing time-varying causal effect moderation in mobile health. J. Am. Stat. Assoc., 113. [doi:10.1080/01621459.2017.1305274](https://doi.org/10.1080/01621459.2017.1305274)
- Robbins, H. (1970). Statistical methods related to the law of the iterated logarithm. Ann. Math. Stat., 41. [doi:10.1214/aoms/1177696786](https://doi.org/10.1214/aoms/1177696786)
- Howard, S. R. et al. (2021). Time-uniform, nonparametric, nonasymptotic confidence sequences. Ann. Stat., 49. [doi:10.1214/20-AOS1991](https://doi.org/10.1214/20-AOS1991)
- Law, A. M. (2015). Simulation modeling and analysis (5th ed.). McGraw-Hill.
- Glasserman, P. and Yao, D. D. (1992). Some guidelines and guarantees for common random numbers. Manag. Sci., 38. [doi:10.1287/mnsc.38.6.884](https://doi.org/10.1287/mnsc.38.6.884)
- Hudgens, M. G. and Halloran, M. E. (2008). Toward causal inference with interference. J. Am. Stat. Assoc., 103. [doi:10.1198/016214508000000292](https://doi.org/10.1198/016214508000000292)
- Simmons, J. P., Nelson, L. D. and Simonsohn, U. (2011). False-positive psychology. Psychol. Sci., 22. [doi:10.1177/0956797611417632](https://doi.org/10.1177/0956797611417632)

## Appendices

Appendices B to K give the measures of the studies, in tables written by program from the library’s records. Each study’s name leads to its page, which holds the design, the limits and what came of it. A value with *against* names the changed arm first. The word after the date is the level of evidence. An interval names its kind. Where none is given, the source gave none.

Need levels run from 0 to 100, and more is better. A game day lasts four real hours in the living world.

## Appendix A. Mechanisms

The methods on which the mechanisms rest, and how closely each is followed. The formulas and parameters of the program are left out of this edition.

**Table A1. The methods and their sources.**

| Component | Source | Relation |
| --- | --- | --- |
| Engine loop | Law (2015) | Implements |
| Sight | Johnson (1958), Beer-Lambert law | Implements |
| Attention | Maximal marginal relevance | Implements |
| Choice of an option | Thompson (1933) | Approximates, as a hybrid |
| Value update | Kalman (1960) | Implements, with adaptive process noise |
| Reward of the needs | Keramati and Gutkin (2014) | Implements |
| Reward as potentials | Ng, Harada and Russell (1999) | Approximates |
| Novelty | Oudeyer and Kaplan (2007) | Implements a count-based bonus, approximates learning progress |
| Value of a good | Wolpert and Tumer (2001) | Approximates |
| Memory activation | Anderson et al. (2004), Pavlik and Anderson (2005) | Implements |
| Belief | Jøsang (2016) | Implements the evidence mapping and trust discounting |
| Source of what is known | Johnson, Hashtroudi and Lindsay (1993) | Inspired by |
| Foresight arbitration | Daw, Niv and Dayan (2005) | Approximates |
| Taste aversion | Rescorla and Wagner (1972) | Implements, with a weight for nearness in time |
| Heat balance | Newton's law of cooling | Implements |
| Sleep | Borbély (1982) | Approximates |
| End of an excursion | Charnov (1976) | Approximates |
| Adaptation of settings | Schweighofer and Doya (2003) | Implements for five settings, within a trust region |
| Test of a candidate harness | Law (2015) | Implements |
| Live guard | Page (1954) | Implements |
| Live trials | Klasnja et al. (2015), Robbins (1970) | Implements |
| Character update | Wrzus and Roberts (2017) | Inspired by |
| Learned outcome table | Witten and Bell (1991) | Implements an interpolated backoff |
| Learned world model for planning | Sutton and Barto (2018) | Proposed, not implemented |

## Appendix B. Instruments and the no-regression gate

**Table B1. What each instrument can answer.**

| Instrument | Question | Limit |
| --- | --- | --- |
| Offline world | What does a change do in a repeatable world? | Its minds do not think as a language model does |
| No-regression gate | Does a change harm survival or the needs? | It detects large harm and never shows benefit |
| Long run | Do the stores of a world stay bounded? | Nothing about behaviour |
| Two arms on one seed | How do two versions part? | Close to independent over a day |
| Transfer of minds | Is what was learned useful elsewhere? | The offline world was too mild to tell |
| Fork with learning frozen | Does learning on help the same body? | Built. Its experiment was not run |
| Randomized trial in the living world | Does a mechanism help here? | One world, and decisions that touch each other |
| Replay of kept moments | What would another model or rule choose? | The choice, and not what follows from it |
| Planted cases for the dream’s test | Would it know a real improvement? | A rule stood in for System 1 |
| Scan at the model’s boundary | Do numbers, ids or unknown names leak? | Only the kinds of leak it looks for |
| Fingerprint of the world | Are two runs one world? | Only what the record of the world holds |

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [The no-regression gate through three months of changes](../../studies/2026-12/no-regression-gate.md) (22 December). Working | Hunger satisfied, first baseline | 95.0 points of 100 |  | 3 worlds |
|  | Shelter, first baseline | 83.2 points of 100 |  | 3 worlds |
|  | Share of the baseline that must be kept *(primary)* | 0.9 ratio |  |  |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/gate-history.dark.svg">
  <img alt="Six small line charts of the no-regression gate from 27 October to 22 December 2026. Hunger, thirst, shelter, health, energy and company stay above the acceptance floor of nine tenths of the baseline in every reading." src="./figures/gate-history.light.svg" width="720">
</picture>

**Reading.** Every reading of the gate that was kept lies above its acceptance floor. Shelter has risen furthest since the baseline.

**Limit.** The gate asks whether something broke, not whether anything improved. Three seeds cannot show a benefit, and its worlds use offline minds, not the models of the living world.

## Appendix C. Offline worlds, one change at a time

A heuristic stands in for System 1 and a template for System 2. These studies can show what a law or a rule does in such worlds. They cannot show what thought is worth. Intervals of October and early November are by pairs of one seed.

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [Speech as acts, and talk in groups](../../studies/2026-10/speech-in-moves.md) (27 October). Working | Lines, typed acts against before *(primary)* | 1,737 against 863 lines, all worlds |  |  |
|  | Trades *(primary)* | 28 against 8 trades, all worlds |  |  |
|  | Lies told, and claims the listener’s eyes refuted | 136 and 209 against 0 all worlds |  |  |
|  | Groups formed once talk may hold up to four | 11 against 0 in nine seeds |  |  |
|  | Words learned from how they are taken: shelter | 80.1 against 82.1, **−1.9** points of 100 | −3.5 to −0.3 (95 % CI) | 16 seeds |
| [Practice only for real work](../../studies/2026-10/practice-for-real-work.md) (29 October). Helpful | Futile acts of the hands, the three seeds *(primary)* | 51 / 57 / 32 against 58 / 73 / 49 % |  | 3 seeds |
|  | Learned worth of grabbing fish by hand, which never works | 0.10 against 0.40 reward units |  |  |
|  | Learned worth of picking fruit | 0.30 against 0.36 reward units |  |  |
| [From loose stuff to the first roof](../../studies/2026-10/shelter-by-hand.md) (30 October). Working | Roofs completed, the three seeds *(primary)* | 1 / 0 / 0 against 0 / 0 / 0 roofs |  | 3 seeds |
|  | Walls standing | 11 / 8 / 7 against 9 / 3 / 7 walls |  | 3 seeds |
|  | Wall frames left unfinished | 10 / 17 / 10 against 22 / 30 / 13 frames |  | 3 seeds |
| [Sky, seasons and rot](../../studies/2026-11/weather-seasons-and-rot.md) (3 November). Working | Winter less summer: hunger satisfied *(primary)* | 92.4 against 92.5, **−0.11** points of 100 | ±2.96 (95 % CI) | 6 seeds |
|  | A changing sky: company *(primary)* | **−2.26** points of 100 | −5.24 to +0.73 (95 % CI) | 12 seeds |
|  | Rot: hunger satisfied, the three seeds *(primary)* | 91.5 / 93.7 / 93.7 against 92.2 / 91.3 / 90.3 points of 100 |  | 3 seeds |
| [Cold, refuge and lying together](../../studies/2026-11/cold-refuge-and-huddling.md) (4 November). Helpful | Refuge by degrees: shelter *(primary)* | **+3.5** points of 100 | ±2.3 (95 % CI) | 12 seeds |
|  | Cold from a heat balance: health *(primary)* | **+0.2** points of 100 | ±0.2 (95 % CI) | 12 seeds |
|  | Lying together: shelter over a week *(primary)* | 51.1 against 43.1 points of 100 |  | 8 seeds |
|  | Lying together: outcomes at a critical need | 283 against 362 a world |  | 8 seeds |
| [One body, one energy](../../studies/2026-11/one-body-one-energy.md) (4 November). Working | Hunger satisfied over a week *(primary)* | 55.2 against 86.7 points of 100 |  | 8 seeds |
|  | Over two days *(primary)* | 88.7 against 93.1, **−4.3** points of 100 | ±1.4 (95 % CI) | 12 seeds |
|  | Outcomes at a critical need | 10.2 against 3.4 % |  | 8 seeds |
|  | Survival *(primary)* | 1.00 against 1.00 share |  | 8 seeds |
| [A look about that goes on](../../studies/2026-11/excursions.md) (5 November). Helpful | System 1 decisions a world *(primary)* | 1,492 against 1,799, **−306** decisions | ±66 (standard error) | 6 seeds |
|  | Shelter | 65.2 against 58.8, **+6.4** points of 100 | ±2.2 (standard error) | 6 seeds |
|  | Company in the gate | 78.6 against 90.2 points of 100 |  | 3 seeds |
| [Sickness, and a weaker body](../../studies/2026-11/sickness-and-vigour.md) (5 November). Working | Sickness: outcomes at a critical need *(primary)* | 319.9 against 282.5, **+37** a world | ±122 (95 % CI) | 8 seeds |
|  | Vigour: outcomes at a critical need *(primary)* | 307.4 against 317.8, **−10** a world | ±40 (95 % CI) | 8 seeds |
|  | Sickness: hunger satisfied | 53.8 against 54.5, **−0.7** points of 100 | ±1.7 (95 % CI) | 8 seeds |
| [A map that stays usable](../../studies/2026-11/a-field-is-one-place.md) (7 November). Helpful | Pawns holding a belief of water *(primary)* | 96 against 58, **+38** points | ±11 (95 % CI) | 4 seeds |
|  | Decisions offered a walk to water *(primary)* | 85 against 5, **+80** points | ±6 (95 % CI) | 4 seeds |
|  | Thirst | 84.3 against 79.0, **+5.2** points of 100 | ±4.3 (95 % CI) | 4 seeds |
|  | Living world before: Aelindra’s places of wild wheat, and of water | 36 and 0 beliefs |  |  |
| [Carrying on, weighed fairly](../../studies/2026-11/carrying-on.md) (7 November). Working | Decisions in which an option set an intention aside *(primary)* | 1.0 against 2.6 % |  | 6 seeds |
|  | Return of an intention a game hour *(primary)* | 0.724 against 0.714 reward units |  | 6 seeds |
|  | Thirst | 70.7 against 75.6 points of 100 |  | 6 seeds |
| [What a good is worth to its holder](../../studies/2026-11/worth-of-goods.md) (9 November). Working | Learned worths below nought *(primary)* | 0 of 319 against 352 of 380 worths |  |  |
|  | Trades, all twelve worlds *(primary)* | 75 against 26, **+4.1** a world | +2.1 to +6.1 (95 % CI) | 12 seeds |
|  | Credit of a trade given to the words that made it: trades | 6.3 against 6.5, **−0.2** a world | −0.5 to +0.2 (95 % CI) | 12 seeds |
| [Coming back to sleep where one has slept](../../studies/2026-11/a-home.md) (10 November). Working | Pawns with a home, a world *(primary)* | 3.3 against 0.8, **+2.5** pawns | 0.5 to 4.5 (95 % CI) | 6 seeds |
|  | Nights at a place slept in before *(primary)* | 21 against 5, **+16** points | 4 to 28 (95 % CI) | 6 seeds |
|  | Shelter | **+2.3** points of 100 | −2.2 to +6.8 (95 % CI) | 6 seeds |
| [Giving, and what it does to regard](../../studies/2026-11/gifts.md) (10 November). Working | Gifts a world *(primary)* | 27.7 against 0, **+27.7** gifts | 21.7 to 33.6 (95 % CI) | 6 seeds |
|  | Change of regard, all pairs *(primary)* | **+9.0** points | 5.1 to 12.9 (95 % CI) | 6 seeds |
|  | Energy | **+1.4** points of 100 | 0.3 to 2.6 (95 % CI) | 6 seeds |
| [Faster meals, richer food](../../studies/2026-11/pace-of-food.md) (10 November). Helpful | Faster eating: hunger satisfied *(primary)* | **+1.8** points of 100 | ±1.7 (95 % CI) | 6 seeds |
|  | Faster eating: shelter | **+9.8** points of 100 | ±7.6 (95 % CI) | 6 seeds |
|  | Food three times as nourishing: hunger satisfied *(primary)* | 95.9 against 93.6 points of 100 |  | 3 seeds |
|  | Living world after the first form: takes that brought nothing | 75 against 17 % |  | 9 pawns |
|  | And after its repair | 11 % |  | 9 pawns |
|  | A drink, median length after and before | 3.0 against 60.0 seconds |  |  |
| [What an edge and a blow can do](../../studies/2026-11/strike-laws.md) (10 November). Working | Company | **+4.0** points of 100 | +0.3 to +7.7 (95 % CI) | 6 seeds |
|  | Energy | **−2.6** points of 100 | −5.3 to +0.1 (95 % CI) | 6 seeds |
| [Why they seldom meet, and three things tried](../../studies/2026-11/why-they-seldom-meet.md) (11 November). Not shown | Knowing where others were: decisions with another in view *(primary)* | **+0.05** share | −0.05 to +0.15 (95 % CI) | 6 seeds |
|  | A search for company, scattered start: decisions with another in view *(primary)* | **+0.28** share | 0.09 to 0.47 (95 % CI) | 6 seeds |
|  | Living world: searches that found anyone | 1 of 68 |  |  |
|  | Living world, 9 November: Dungar’s nearest neighbour | 938 tiles |  |  |
| [Thirty-three comparisons of one mechanism at a time](../../studies/2026-11/paired-mechanism-gates.md) (27 November). Working | Sleep described in words: shelter | **+2.31** points of 100 | +0.14 to +4.47 (95 % CI) | 16 seeds |
|  | The inner loop: thirst | **+0.79** points of 100 | −0.08 to +1.67 (95 % CI) | 16 seeds |
|  | Notes and the curator: shelter | **−0.45** points of 100 | −2.04 to +1.14 (95 % CI) | 16 seeds |
|  | Tending weighed as a whole: hunger | **+0.38** points of 100 | ±0.49 (95 % CI) | 6 seeds |
| [Skills made in sleep from what kept working](../../studies/2026-11/skills-from-what-worked.md) (27 November). Working | Offline worlds in which a skill formed *(primary)* | 10 against 0 of 16 |  |  |
|  | Living world, thirteen days: skills made from what kept working, and retired since | 122 and 80 skills |  |  |
|  | Skill runs that succeeded, by the count of that day | 214 of 227 |  |  |
| [When a body’s reflex acts and when it waits for the mind](../../studies/2026-11/when-a-reflex-acts.md) (30 November). Working | Falls under a critical line answered by a reflex *(primary)* | 34 of 106 |  | 106 falls |
|  | Times a hunger or thirst already stood under its line as an arm woke; none had an alarm | 324 times |  |  |
| [Water believed gone while it lay there](../../studies/2026-12/water-at-its-shore.md) (8 December). Working | False endings, the four seeds *(primary)* | 0 / 0 / 0 / 0 against 5 / 3 / 1 / 2 beliefs |  | 4 seeds |
|  | Living record to 17 November: beliefs of water ended while the water stood | 44 of 79 |  |  |
|  | Thordak’s learned half-life of water, with 16 false endings; Dungar’s, with none | 228 against 3,383 game hours |  |  |
| [A glance at the end of each leg](../../studies/2026-12/glance-at-each-leg.md) (10 December). Working | Share of an excursion spent walking *(primary)* | **+0.219** share | +0.174 to +0.264 (95 % CI) |  |
|  | Decisions | **+12.3** % | +5.7 to +18.8 (95 % CI) |  |
|  | Share of acted time in looks about | **−0.054** share | −0.067 to −0.041 (95 % CI) |  |
| [Paying one over the count instead of one over its square root](../../studies/2026-12/counts-that-fall-faster.md) (15 December). Not shown | Futile repeats, difference of the means *(primary)* | **−0.0004** share | ±0.0169 (spread of the six differences (SD)) | 6 pairs |
|  | Paid a futile repeat (seed 9) | 0.015 against 0.057 reward units |  |  |
| [Paying for novelty at the choice instead of in the reward](../../studies/2026-12/novelty-at-the-choice.md) (20 December). Not shown | Futile repeats, share of the acts of the hands *(primary)* | 0.098 against 0.075, **+0.022** share | −0.024 to +0.068 (90 %, unpaired CI) | 6 and 6 worlds |
|  | Different results known, a pawn | 38.8 against 43.3, **−4.5** results a pawn | −7.7 to −1.4 (90 %, unpaired CI) | 6 and 6 worlds |
|  | Reward of an outcome from practice | 0.077 against 0.083, **−0.006** reward units | −0.009 to −0.003 (90 %, unpaired CI) | 6 and 6 worlds |
| [What a body can carry](../../studies/2026-12/what-a-body-can-carry.md) (21 December). Working | A limit of weight: hunger satisfied *(primary)* | **−0.1** points of 100 | ±1.6 (95 % CI) | 8 seeds |
|  | A limit of volume: takes a world *(primary)* | **+107** takes | ±41 (95 % CI) | 6 seeds |
|  | Living world before: wheat Morgath carried | 906 grains, 27 litres with the rest |  |  |
|  | Fish a body could hold until 21 December | 162 fish |  |  |
| [One base, two draws: fresh ground and the price of shelter](../../studies/2026-12/fresh-ground-and-sowing.md) (22 December). Working | A third of the stones: shelter at decisions *(primary)* | 65.2 against 75.1, **−9.92** points of 100 | −15.94 to −3.90 (90 % CI) | 6 seeds |
|  | All stones kept, gathered, first six seeds: shelter at decisions *(primary)* | **−7.9** points of 100 | −10.1 to −5.7 (90 % CI) | 6 seeds |
|  | The same ground on six new seeds *(primary)* | 71.0 against 66.8, **+4.3** points of 100 | −4.3 to +12.8 (90 % CI) | 6 seeds |
|  | Acts that cut or felled, a third of the stones | 58.0 against 29.2, **+28.83** a world | +15.31 to +42.36 (90 % CI) | 6 seeds |
| [One decision, sixteen acts](../../studies/2026-12/runs-without-a-choice.md) (22 December). Working | Futile repeats a world *(primary)* | 20.2 against 31.5, **−11.3** repeats | −23.3 to +0.7 (90 % CI) | 6 seeds |
|  | Long works that reached a result | 2.33 against 2.17, **+0.17** a world | −0.17 to +0.50 (90 % CI) | 6 seeds |
|  | Living record: grains Vaelith’s skill put down, and seeds that took | 163 and 0 acts |  |  |
|  | Of those, marked a success step by step | 163 of 163 |  |  |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/paired-comparisons.dark.svg">
  <img alt="A list of thirty-three differences in need levels with intervals, grouped by need. About half cross zero. Clearly above zero, among others: company with production by hand and with the search for company, thirst with a field as one place, shelter with graded refuge, the chosen excursion and the pace of eating. Clearly below zero, among others: hunger with one body, one energy." src="./figures/paired-comparisons.light.svg" width="720">
</picture>

**Reading.** Most changes left the needs where they were. The few clear gains came from changes to the body and the world around it, seldom from changes to the mind.

**Limit.** Offline minds are heuristic, worlds are short, and thirty-three intervals at 95 % would show one or two “clear” differences by chance alone. A level kept is no proof that the mechanism did nothing else.

## Appendix D. Foresight, expectation and learning over time

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [What an act is foreseen to earn, weighed in the decision](../../studies/2026-11/foresight-in-the-decision.md) (1 November). Helpful | Injuries, seeds 42 / 123 / 7 *(primary)* | 0 / 2 / 0 against 24 / 4 / 0 a world |  | 3 worlds |
|  | Error on known acts, forecast against learned value (seed 42) *(primary)* | 0.032 against 0.100 reward units (RMSE) |  |  |
|  | Futile acts of the hands, seeds 42 / 123 / 7 | 38 / 49 / 40 against 48 / 42 / 32 % |  | 3 worlds |
| [One expectation for choosing and for learning](../../studies/2026-11/one-expectation.md) (7 November). Working | The three changes together, share explained *(primary)* | 0.35 against −0.08, **+0.43** share | ±0.02 (95 % CI) | 6 seeds |
|  | The same, return a game hour *(primary)* | **+0.003** reward units | ±0.004 (95 % CI) | 6 seeds |
|  | Taking the shared pool away, alone | **−0.31** share | ±0.05 (95 % CI) | 6 seeds |
|  | On 20,143 living outcomes, all three | 0.56 against 0.31 share |  |  |
| [Learning again when the world changes its level](../../studies/2026-11/relearning-after-a-change.md) (7 November). Working | Third change, variance of the whole history *(primary)* | 52 outcomes |  |  |
|  | Third change, variance with forgetting *(primary)* | 4 outcomes |  |  |
|  | Share explained in cells that varied, living record | 0.285 against 0.136 share |  |  |
| [Can a condition be learned from a pawn’s own record?](../../studies/2026-12/a-condition-from-evidence.md) (21 December). Not shown | Rubs in rain that lit | 0 of 538 |  | 538 rubs |
|  | Rubs in dry weather that lit | 272 of 579 |  | 579 rubs |
|  | Surprise with no condition *(primary)* | 0.563 nats an act |  |  |
|  | Surprise with the condition learned *(primary)* | 0.410 against 0.563 nats an act |  |  |
|  | Surprise with the condition given | 0.362 against 0.563 nats an act |  |  |
| [Imagination held against the world](../../studies/2026-12/foresight-of-the-hands.md) (22 December). Working | Acts whose outcome was foreseen *(primary)* | 96.45 % |  | 119,382 acts |
|  | Offline, seed 42, before places out of reach were known | 92 % |  | 639 acts |
|  | Offline, learned effect profiles | 98 % |  | 733, 628 and 759 acts |
|  | Imagination’s misses that a profile covered (three seeds) | 2 of 14, 8 of 16, 9 of 19 acts |  |  |
| [How expectation and reward change with age](../../studies/2026-12/learning-curves.md) (22 December). Working | Reward an outcome at 3 to 7 game days | 0.17 reward units |  | 9 pawns |
|  | Reward an outcome at 255 to 511 game days | 0.03 reward units |  | 9 pawns |
|  | Error of expectation at 3 to 7 game days | 0.074 reward units |  | 9 pawns |
|  | Error of expectation at 255 to 511 game days | 0.025 reward units |  | 9 pawns |
|  | Share explained at 3 to 7 game days *(primary)* | 0.18 share |  | 9 pawns |
|  | Share explained at 31 to 63 game days, the best bin *(primary)* | 0.44 share |  | 9 pawns |
|  | Share explained at 255 to 511 game days *(primary)* | 0.06 share |  | 9 pawns |
|  | Offline, first game day: share explained before and after the change | −0.28 against −0.45 share | ±0.12 (95 % CI) | 36 pawns |
| [A first model of outcomes, learned from a pawn’s own record](../../studies/2026-12/learned-outcome-model.md) (22 December). Working | Surprise by the base rate | 2.806 bits an act |  |  |
|  | Surprise by the act and the kind of thing (B) *(primary)* | 0.579 bits an act |  |  |
|  | Surprise with the parts of untried acts (C over parts) *(primary)* | 0.360 bits an act |  |  |
|  | Cells frozen five days before the acts foretold *(primary)* | 1.273 against 0.198 bits an act |  |  |
|  | Cells that went on learning *(primary)* | 0.198 bits an act |  |  |
|  | Living world: stated chance 0.79, share that came | 0.635 against 0.792 share |  | 636 forecasts |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/outcome-cells.dark.svg">
  <img alt="Left, horizontal bars of surprise in bits per act: 2.81 for the base rate, 0.79 for the act and tool, 0.58 with the kind of thing, 0.55 with the memory of the thing, 0.36 with the parts of untried acts. Right, a calibration plot of six bands of stated chance against the share that came; the lowest and highest bands lie on the diagonal and the middle ones below it: 0.79 stated, 0.64 came." src="./figures/outcome-cells.light.svg" width="720">
</picture>

**Reading.** The more precisely a prediction keeps the act, the thing and what that thing last gave, the fewer surprises are left. In the living world chances near nought and near one came true as stated, while those in between were set too high.

**Limit.** Most acts are repeats of acts already known, which makes them easy. These cells are the observer’s: no pawn reads them or decides by them, so nothing here is a benefit to a pawn.

## Appendix E. Tests of what knowledge is worth to a body

Two of these failed before they could answer, and one carried minds into worlds too mild to need them.

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [Minds carried to an unseen world](../../studies/2026-11/transfer-of-minds.md) (7 November). Not shown | Study 1: thirst, everything less nothing *(primary)* | **−0.04** points of 100 | −0.56 to +0.49 (95 % CI) | 16 seeds |
|  | Study 2: first drink, everything carried against nothing *(primary)* | 18.0 against 14.5, **+3.5** game hours | +0.4 to +6.7 (95 % CI) | 16 seeds |
|  | Study 3: thirst after 72 game hours *(primary)* | **+1.9** points of 100 | −3.2 to +7.0 (95 % CI) | 16 seeds |
| [The first experiment: no world hard enough and fit to live in](../../studies/2026-11/first-experiment-calibration.md) (30 November). Not shown | Mildest rung *(primary)* | 0.032 share of time |  | 6 worlds |
|  | Fourth rung *(primary)* | 0.108 share of time |  | 6 worlds |
|  | Fifth rung, one node of food in a hundred *(primary)* | 0.774 share of time |  | 6 worlds, 14 of 36 pawns dead |
|  | Sixth rung *(primary)* | 0.741 share of time |  | 6 worlds, 20 of 36 pawns dead |
| [One pawn, two minds](../../studies/2026-11/one-pawn-two-minds.md) (30 November). Not shown | With 23 places of wheat believed in: walked to food and full in | 1.3 game hours (an hour and a third) |  |  |
|  | Put back to birth: thin meals eaten, never above its line in 48 game hours | 16 meals |  |  |
| [Set down far from what they know](../../studies/2026-12/translocation-benchmark.md) (1 December). Not shown | Pawns the engine could walk to the nearest food they believed in, set down 400 tiles off *(primary)* | 2 of 6 |  |  |
|  | The same at 800 tiles *(primary)* | 0 of 6 |  |  |
| [When knowing pays](../../studies/2026-12/when-knowing-pays.md) (1 December). Not shown | Beyond which the engine refuses the walk to a known place | 300 tiles, about |  |  |
| [The food probe: a calibration that failed](../../studies/2026-12/food-probe.md) (5 December). Not shown | Worlds left out before the fork, where at most 4 were allowed *(primary)* | 11 of 12 |  |  |
|  | Pawns eligible for the probe *(primary)* | 6 of 72 |  |  |
|  | Safe first meals, record at certainty less record let go, where 0.25 was asked *(primary)* | 0.00 share |  |  |

## Appendix F. Randomized trials in the living world

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [Why System 2 is seldom asked](../../studies/2026-11/how-often-thought-is-asked.md) (7 November). Working | Marked as deserving thought *(primary)* | 14.6 % |  | 2,785 decisions |
|  | Of all, refused as not worth its cost | 4.4 % |  |  |
|  | Of all, thought over *(primary)* | 8.0 % |  |  |
| [Do the rules a pawn writes for itself help it?](../../studies/2026-11/notes-trial.md) (21 November). Working | Notes judged by 21 November *(primary)* | 120 notes |  | 362 on trial |
|  | Clearly helpful *(primary)* | 0 of 120 |  |  |
|  | Clearly helpful on 7 November | 1 of 88 |  |  |
| [Telling System 2 what its pawn’s own tries came to](../../studies/2026-12/own-tries.md) (18 December). Helpful | Acted on an option whose words said nothing came of it *(primary)* | 0.045 against 0.080, **−0.035** share | −0.050 to −0.020 (95 % CI) | 1,761 and 1,667 |
|  | First step came only to nothing or to a hurt | **−0.034** share | −0.058 to −0.009 (95 % CI) |  |
|  | Acted on an option whose words named a gain | **+0.056** share | +0.032 to +0.080 (95 % CI) |  |
|  | Acted on another option, where the first choice leaned futile | **+0.128** share | +0.008 to +0.248 (95 % CI) |  |
| [What deliberation by a language model adds to a decision](../../studies/2026-12/worth-of-thought.md) (22 December). Working | Deserved thought, 21 November *(primary)* | **−0.014** reward units | ±0.041 (95 % anytime-valid margin) | 605 and 605 |
|  | Just below the bar, 21 November | **−0.006** reward units | ±0.035 (95 % anytime-valid margin) | 655 and 2,836 |
|  | Deserved thought, 22 December *(primary)* | **−0.0065** reward units | ±0.0208 (95 % anytime-valid margin) | 2,253 and 2,381 |
|  | Just below the bar, 22 December | **−0.0141** reward units | ±0.0175 (95 % anytime-valid margin) | 2,071 and 9,115 |
|  | In danger, 22 December | **−0.099** reward units | ±0.261 (95 % anytime-valid margin) | 131 and 26 |
| [Is a plan worth keeping?](../../studies/2026-12/plans-trial.md) (22 December). Working | Goals completed, 21 November *(primary)* | **−0.08** a window | ±1.90 (95 % CI) | 673 and 620 windows |
|  | Goals completed, 22 December *(primary)* | **−2.18** a window | ±1.64 (95 % CI) | 9 pawns |
|  | Recoveries after a failure, 22 December *(primary)* | **−0.59** a window | ±0.26 (95 % CI) | 9 pawns |
|  | Futile acts of the hands, 22 December *(primary)* | **−0.92** a window | ±0.41 (95 % CI) | 9 pawns |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/plans-by-pawn.dark.svg">
  <img alt="Three groups of nine dots, one per pawn, with means and 95 percent intervals. Intentions completed −2.2 plus or minus 1.6, recoveries −0.6 plus or minus 0.3, futile acts −0.9 plus or minus 0.4." src="./figures/plans-by-pawn.light.svg" width="720">
</picture>

**Reading.** Plans kept went with fewer futile acts, but also with fewer goals completed and fewer recoveries. Read together they do not show that planning helps.

**Limit.** An exploratory reading of a trial with no fixed end, several measures and no correction for their number. A window with fewer acts scores lower on every count, so the three differences may be one.

## Appendix G. Replays on kept records

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [A starving pawn’s last decisions, thought over again](../../studies/2026-11/starvation-replay.md) (6 November). Not shown | 4B, rule without a label: rest or sleep *(primary)* | 19, 17, 16 of 32 |  | 3 replays |
|  | 4B, rule without a label: a search for food *(primary)* | 3, 1, 2 of 32 |  | 3 replays |
|  | 9B, without a label: rest or sleep *(primary)* | 5, 6 of 32 |  | 2 replays |
|  | 9B, without a label: a search for food *(primary)* | 11, 15 of 32 |  | 2 replays |
| [Finding the food that sickened](../../studies/2026-12/sickness-and-blame.md) (1 December). Working | Grukha: strength of the true cause, against the highest innocent food *(primary)* | 1.00 against 0.24 strength |  |  |
|  | Morgath: raw fish, against wheat *(primary)* | 0.70 against 0.18 strength |  |  |
|  | Chance used by foresight where the true chance is 0.10 | 0.10 probability |  |  |
|  | Sicknesses in the living record | 52 sicknesses |  | nine of ten pawns |
|  | Pale spotted mushroom, the same pawn sickened by it again | 36 of 45 |  |  |
| [Walks the engine could not find](../../studies/2026-12/walk-reach.md) (1 December). Working | Journeys under 250 tiles that were refused *(primary)* | 0 of 317 |  |  |
|  | Journeys over 320 tiles that were refused *(primary)* | 2 of 2 |  |  |
|  | Random walks on one landmass whose search ran out, though a way exists | 227 of 404 |  |  |
| [What drawing an option that instinct disliked brings](../../studies/2026-12/conflict-with-instinct.md) (7 December). Working | What the intention brought *(primary)* | **+0.012** reward units | ±0.020 (95 % CI) | 9 pawns |
|  | Randomized decisions comparing thought with instinct, no difference seen | 231 decisions |  |  |
|  | Share of model-written memory shown, against the return | **0.024** r | ±0.029 (95 % CI) | 4,581 decisions |
| [What the reward pays for](../../studies/2026-12/what-the-reward-pays-for.md) (7 December). Working | Novelty of place | 47 % of all reward |  |  |
|  | Novelty of the kind of act | 36 % of all reward |  |  |
|  | Practice | 14 % of all reward |  |  |
|  | Needs of the body | 4 % of all reward |  |  |
|  | Needs, practice and other, on 4,053 decisions | 4 / 10 / 86 % of the pay |  | 4,053 decisions |
|  | Pay for a place that went to places met a hundred times or more | 34.6 % of the place’s pay |  |  |
| [Memory replayed under other rules](../../studies/2026-12/memory-variants.md) (11 December). Not shown | Decisions with a lived episode, control *(primary)* | 0.291 share |  |  |
|  | The same, salience alike for every kind *(primary)* | 0.432 against 0.291 share |  |  |
|  | The same, no practice *(primary)* | 0.507 against 0.291 share |  |  |
|  | Unproven conclusions recalled, salience alike against control | 441 against 9 lines |  |  |
| [Judging a conclusion in company and alone](../../studies/2026-12/gate-for-conclusions.md) (15 December). Not shown | Unsupported claims accepted, in company *(primary)* | 20 of 41 |  |  |
|  | Unsupported claims accepted, alone *(primary)* | 3 of 41 |  |  |
|  | Supported claims accepted, in company *(primary)* | 13 of 14 |  |  |
|  | Supported claims accepted, alone *(primary)* | 5 of 14 |  |  |
|  | Area under the ROC curve, alone less in company | **+0.061** area | −0.069 to +0.189 (95 %, bootstrap CI) |  |
| [Rules and conclusions held against what followed](../../studies/2026-12/conclusions-and-rules-weighed.md) (19 December). Working | Borne out, as an association *(primary)* | 592 of 3,042 |  |  |
|  | No effect seen *(primary)* | 847 of 3,042 |  |  |
|  | Refuted *(primary)* | 170 of 3,042 |  |  |
|  | A common reader’s wrong matches, first labelled set | 3 of 24 |  |  |
|  | After its repair, second set | 1 of 28 |  |  |
| [How much does what was learned weigh in a choice?](../../studies/2026-12/learned-value-in-the-choice.md) (19 December). Working | Probabilities moved when the learned worth is left out *(primary)* | 0.016 total variation |  | 18,770 decisions |
|  | Most likely option changed by the learned worth | 2.9 % |  | 18,770 decisions |
|  | Pairs turned where System 1 all but tied them | 9.4 % |  | 5,012 pairs |
|  | Pairs turned where System 1 told them clearly apart | 0.0 % |  | 345,252 pairs |
| [Why old, reliable acts rank below young, futile ones](../../studies/2026-12/value-order-and-age.md) (20 December). Working | Right order, both done about equally often (within one and a half times), stored worth | 84 % |  | 130 pairs |
|  | Right order, the reliable act done over three times as often, stored worth | 19 % |  | 1,127 pairs |
|  | Right order, every row of three tries or more, stored worth against worth without newness *(primary)* | 34 against 85 % |  | 1,579 pairs |

## Appendix H. Dreams, drifts and the revision of settings

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [How well can a dream tell a better mind?](../../studies/2026-11/can-a-dream-tell.md) (11 November). Working | A mind against itself: adopted *(primary)* | 0 of 18 |  |  |
|  | A planted harm: adopted; gain below nought in 15 of 18 *(primary)* | 0 of 18 |  |  |
|  | The repair of that harm: adopted *(primary)* | 3 of 18 |  |  |
|  | Spread of a moment’s gain, one revision (Dungar 14): new estimator against old | 0.0016 against 0.0157 reward units |  |  |
| [Where the inner loop loses its signal](../../studies/2026-12/where-the-inner-loop-loses-its-signal.md) (6 December). Working | A setting worth nothing: banked in one direction, and in the other *(primary)* | 18, 18 % |  |  |
|  | A setting worth the record’s largest slope: the right way, the wrong way *(primary)* | 25, 13 % |  |  |
|  | A setting worth ten times that: the right way | 80 % |  |  |
| [What a dream leaves out of its sum](../../studies/2026-12/what-a-dream-leaves-out.md) (9 December). Working | Difference of the full gain and the gain as judged, median *(primary)* | 0.000001 reward units |  |  |
|  | The largest | 0.027 reward units |  |  |
| [Two hundred revisions dreamed, one adopted](../../studies/2026-12/dreams-and-harness-revision.md) (22 December). Working | Revisions judged to 22 December *(primary)* | 205 revisions |  |  |
|  | Adopted *(primary)* | 1 of 205 |  |  |
|  | System 2’s proposals since the better estimator, to 17 November: mean gain | −0.00056 reward units |  | 23 dreams |
|  | Banked drifts in the same time: mean gain | 0.00012 reward units |  | 17 dreams |

## Appendix I. Readings of the living world

These describe. They have no control.

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [Water at its feet](../../studies/2026-11/at-the-bodys-limit.md) (5 November). Not shown | First decision: chance the policy gave the drink, with System 1’s liking of it | 0.32 against 0.34 probability |  |  |
|  | Second decision, the same | 0.33 against 0.31 probability |  |  |
| [Spent, and still not asleep](../../studies/2026-11/a-tired-body-that-stays-awake.md) (15 November). Working | By day with energy under 10: sleep taken *(primary)* | 1 of 64 |  |  |
|  | By night with energy under 10: sleep taken *(primary)* | 0 of 22 |  |  |
| [How the lighting of fires spread](../../studies/2026-11/what-catches-fire.md) (15 November). Working | Ignitions of a thing in the hand, which burnt nothing *(primary)* | 262 of 540 |  |  |
|  | Real fires that burnt a plant where it stood *(primary)* | 196 of 278 |  |  |
|  | Fires lit since 13 November, and things cooked on them | 537 and 1  |  |  |
| [A fear that was passed on](../../studies/2026-11/a-guard-that-spread.md) (21 November). Working | Pawns burnt by taking something burning, 12 to 14 November | 3 pawns |  |  |
|  | Others who held the guard within three days with no burn of their own | 5 pawns |  |  |
|  | Of the 13 guards against burning things held on 19 December, those that say it kills | 12 of 13 |  | 13 guards |
| [Are the pawns’ beliefs true?](../../studies/2026-11/beliefs-against-the-world.md) (21 November). Working | All beliefs of places *(primary)* | 95 % |  | 283 beliefs |
|  | Of a shelter | 63 % |  | 19 beliefs |
|  | Only told by another | 57 % |  | 7 beliefs |
|  | Held with a strength under 0.1 | 29 % |  | 14 beliefs |
|  | Held with a strength over 0.5 | 100 % |  | 141 beliefs |
| [Who a life makes](../../studies/2026-11/character-over-nights.md) (21 November). Working | Aelindra: total movement, and its largest, in curiosity | 0.201 of a scale from 0 to 1 |  |  |
|  | Thordak: total movement | 0.036 of a scale from 0 to 1 |  |  |
|  | Offline: spread of curiosity over pawns | 0.062 against 0.056 SD |  | 6 seeds |
|  | Offline: shelter | **−5.7** points of 100 |  | 6 seeds |
| [Honest words that turned out wrong](../../studies/2026-11/honest-words-belied.md) (27 November). Working | Contradicted claims that were lies | 132 claims |  |  |
|  | Contradicted claims that were honest | 36 claims |  |  |
|  | Honest claims taken as a betrayal | 25 of 36 |  |  |
| [How much food the land bears](../../studies/2026-12/land-and-need.md) (1 December). Working | Safe food a bare hand can gather, against what nine foragers need | 2,100 times |  |  |
|  | The same, against what they ate | 1,400 times |  |  |
|  | Places where a pawn decided with a safe source within 16 tiles | 85 % |  |  |
|  | Median distance to the nearest safe source | 6 tiles |  |  |
| [The death of Borin](../../studies/2026-12/starvation-of-borin.md) (1 December). Not shown | Median distance to the nearest safe food a hand plucks, his last game day | 103 tiles |  | 63 decisions |
|  | Median distance to a pale spotted mushroom patch | 13 tiles |  | 63 decisions |
| [A skill that succeeded by doing nothing](../../studies/2026-12/success-of-a-skill.md) (6 December). Working | Morgath’s “stack reeds for shelter”: uses by 6 December, all counted a success | 146 uses |  |  |
|  | The same skill, uses in its whole life | 282 uses |  |  |
|  | Blows at reeds with a stalk that never gave anything, each paid as practice | 223 blows |  |  |
| [“Your reed roof”](../../studies/2026-12/someone-elses-roof.md) (10 December). Working | Honest claims of a reed roof belied, and those told with the teller’s “your” | 17 and 6 claims |  |  |
| [What memory keeps, and what it brings to a decision](../../studies/2026-12/what-memory-keeps.md) (11 December). Working | Recalled lines that are conclusions of the pawn’s own reflection *(primary)* | 0.679 share |  | 28,859 lines |
|  | Of the lines a decision named as bearing on it *(primary)* | 0.809 share |  | 3,763 citations |
|  | Recalled lines that are lived episodes *(primary)* | 0.039 share |  | 1,660 lines |
|  | Lived episodes among the lines named *(primary)* | 0.009 share |  | 43 citations |
|  | Time until a supported conclusion, never practised, is the weakest memory of a full store (median) | 7,975.8 game hours (55 days) |  |  |
|  | The same for an episode of an act | 27.5 game hours |  |  |
| [Why the fields lean to the north](../../studies/2026-12/where-a-seed-goes.md) (11 December). Working | New patches due north of the thing aimed at, of 101 on one of the four sides *(primary)* | 82 patches |  |  |
|  | Due east *(primary)* | 4 patches |  |  |
| [What pawns build, and whether it serves them](../../studies/2026-12/structures-and-shelter.md) (19 December). Working | Roofs Dungar raised that stood on 16 December, and those of them he is known to have slept under *(primary)* | 13 and 3 roofs |  |  |
|  | Nights under a roof of its own, all pawns, readable nights *(primary)* | 4 of 69 |  |  |
|  | Refuge at the middle of a 3 by 3 ring of walls with no roof | 0.35 share of full cover |  |  |
|  | A nook of stone, fourteen joins, by a novice | 14 minutes |  |  |
| [Whose earlier act is this?](../../studies/2026-12/earlier-acts.md) (20 December). Working | Takes of what another pawn had left *(primary)* | 36 % |  | 1,062 takes |
|  | Reaped from its own sowing *(primary)* | 46 judged links |  |  |
|  | Reaped from another’s sowing *(primary)* | 128 judged links |  |  |
|  | Grain taken from standing patches that a pawn had sown | 96 % |  | 2,786 units |
|  | Sowings reaped by the sower | 48 of 255 |  |  |
|  | Right links by kind, tile and count | 89 % |  |  |
|  | Nights slept under a roof of its own | 4 of 69 |  |  |
| [Seventy grains put down one by one](../../studies/2026-12/what-a-stack-is.md) (21 December). Working | Of the units Vaelith gathered, put down; and of those, taken up again | 269 and 17 units |  |  |
|  | Grains placed on a wheat patch that went in, all pawns *(primary)* | 92 of 706 |  |  |
|  | Units taken up in one act, and put down in one | 43 and 1 units |  |  |
| [Promises kept and broken](../../studies/2026-12/promises-kept-and-broken.md) (22 December). Working | Promises of mushrooms kept, broken | 0, 10 promises |  |  |
|  | Promises of wheat kept, broken | 4, 1 promises |  |  |
|  | Promises of peace kept, broken | 9, 1 promises |  |  |
|  | Promises of credit made offline, 12 worlds | 0 promises |  |  |
|  | Promises of peace kept, by 22 December | 144 of 153 settled |  | 153 promises |
|  | Promises of a thing kept, by 22 December | 94 of 319 settled |  | 319 promises |
| [A rule about talk, credited by the walk to the talk](../../studies/2026-12/a-rule-credited-by-a-walk.md) (22 December). Working | Uses above and below what was expected | 2 and 26 of 28 |  |  |
|  | The walk by which one talk was judged | 0.2 seconds |  |  |
| [Is a pawn’s way of choosing its own?](../../studies/2026-12/individuality-of-choice.md) (22 December). Working | 7 November: with its own other days *(primary)* | 0.30 against −0.05 r |  | 27 pawn-days |
|  | 15 November: with its own other days *(primary)* | 0.11 to 0.17 against −0.03 r |  |  |
| [Who taught whom](../../studies/2026-12/social-learning-of-skills.md) (22 December). Working | Skills that came by words, thirteen days | 67 skills |  |  |
|  | Skills taken from watching, thirteen days | 93 skills |  |  |
|  | Taught skills the learner already had one of *(primary)* | 54 of 67 |  |  |
|  | Lessons in gathering flax, which has no use in the world | 15 lessons |  |  |
|  | Living skills on 22 December that came from another pawn *(primary)* | 46 % of 99 |  |  |
| [Talk, trade, homes and bands over seven weeks](../../studies/2026-12/society-by-day.md) (22 December). Working | Lines said on 13 November, the busiest of four days | 957 lines |  |  |
|  | Trades the same day | 25 trades |  |  |
|  | Promises made, kept and broken the same day | 17 / 3 / 10 promises |  |  |
| [The living world, day by day](../../studies/2026-12/the-living-world-in-days.md) (22 December). Working | Share of the time with hunger at or under its line, 117 pawn game days to 17 November | 4 % of the time |  | 117 pawn game days |
|  | Food sources used by more than one pawn | 8 % of the sources |  |  |
| [What the pawns do with their time](../../studies/2026-12/use-of-time.md) (22 December). Working | A walk and its look about, 11 November | 40.7 % of acted time |  |  |
|  | Sleep, 11 November | 26.6 % of acted time |  |  |
|  | Hand acts that came to nothing, 11 November | 10.3 % of acted time |  |  |
|  | Blows, rubs and joins that came to nothing, whole record to 17 November | 62 / 66 / 82 % |  |  |

## Appendix J. At the boundary of the language models

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [Words that name only what is there](../../studies/2026-11/grounded-words.md) (5 November). Helpful | Memories of talk with a thing absent from the world (seed 7) *(primary)* | 4 of 212 against 20 of 154 memories |  |  |
|  | The living world before | 28 of 124 |  |  |
|  | Names used before their owner was known by name | 0 of 16,666 |  |  |
| [Skills written by a language model](../../studies/2026-11/skills-written-by-a-model.md) (5 November). Working | Proposals that pass the check *(primary)* | 8 of 8 against 0 of 30 proposals |  |  |
|  | Of those, passed rehearsal in imagination *(primary)* | 0 of 8 |  |  |
| [Practised more, forgotten sooner](../../studies/2026-11/practised-memories.md) (6 November). Working | After 180 game days, the oldest dropped at the cap *(primary)* | 0.17 probability |  |  |
|  | The same, with the first kept *(primary)* | 0.83 against 0.17 probability |  |  |
|  | The same, no cap | 0.90 probability |  |  |

## Appendix K. Reproducibility and validity

To repeat an offline study is to run new seeds, and enough of them. By the spread measured between worlds, a difference of a tenth in shelter takes about 56 worlds an arm to be seen four times in five.

| Study | Measure | Result | Uncertainty | n |
| --- | --- | --- | --- | --- |
| [What one seed fixes, and how many worlds a study needs](../../studies/2026-11/reproducibility-and-design.md) (11 November). Working | Correlation of the arms by seed, number of decisions *(primary)* | +0.11 r |  | 15 pairs |
|  | Worlds an arm to see a tenth of the shelter level | 56 worlds an arm |  |  |
|  | Shelter in four worlds of seed 7 | 52.3 to 78.7 points of 100 |  |  |
| [What a look can say of a thing not there](../../studies/2026-11/what-a-look-can-say-of-absence.md) (23 November). Working | Tiles ruled in plain view that the look did not see *(primary)* | 0 of 218,339 |  |  |
|  | A wheat patch recognised, in plain view | 1.000 probability |  |  |
|  | A loose grain of wheat recognised, in plain view | 0.006 probability |  |  |
| [A roof of logs that gives way, one of branches that stands](../../studies/2026-12/log-or-branch.md) (19 December). Not shown | Two logs held: roofs that stood, heaviest first as today *(primary)* | 2 of 8 |  |  |
|  | A rule carried from one roof to the next *(primary)* | 7 of 8 |  |  |
|  | Thompson sampling, a draw a part *(primary)* | 38 of 48 |  |  |
| [Struck, and still choosing what to say](../../studies/2026-12/blow-and-reaction.md) (22 December). Working | Waiting on System 2: a new decision asked *(primary)* | 23 against 8,659 ms |  | 10 blows |
|  | Reflecting: a new decision asked *(primary)* | 61 against 3,592 ms |  | 10 blows |
|  | Living record: attacks that struck nobody and were counted a success | 26 of 38 |  |  |
| [How long should a blow take?](../../studies/2026-12/how-long-a-blow-should-take.md) (22 December). Not shown | Deaths today, five minutes a blow *(primary)* | 0 of 72 |  |  |
|  | Deaths at one second and a reach of five tiles *(primary)* | 13 of 72 |  |  |
|  | One stroke of an axe: by the laws of matter, and by the older rule for attacks | 11.9 against 9.2 health of 100 |  |  |
|  | One blow of a bare hand, by each | 0 against 4.6 health of 100 |  |  |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./figures/one-seed-many-worlds.dark.svg">
  <img alt="Two bar panels for four worlds of seed 7. Decisions: 1,101, 1,055, 940 and 1,006. Shelter: 52.3, 57.2, 69.6 and 78.7." src="./figures/one-seed-many-worlds.light.svg" width="720">
</picture>

**Reading.** A change that touches no behaviour still gave another world: up to 15 % fewer decisions and 26 points more shelter. Two worlds of one seed are therefore no natural pair.

**Limit.** One seed and one length of run. Repeating the very same version with the same seed gives the very same world.

## Appendix L. Corrections

**Table L1. Statements of the project that were withdrawn or narrowed.**

| Study | Was said | Now read as |
| --- | --- | --- |
| [What one seed fixes, and how many worlds a study needs](../../studies/2026-11/reproducibility-and-design.md) | Differences over the same seeds are read as paired by nature. | Pairing by seed gained nothing for a day’s totals. Studies before 12 November used paired intervals, which hold as intervals but not as evidence of precision. |
| [Why they seldom meet, and three things tried](../../studies/2026-11/why-they-seldom-meet.md) | The search for company raises meetings (+0.28). | True offline. In the living world it led pawns away from one another. |
| [How the lighting of fires spread](../../studies/2026-11/what-catches-fire.md) | 540 fires. | 278 fires. The other 262 were counted as success and practice, and burnt nothing. |
| [Do the rules a pawn writes for itself help it?](../../studies/2026-11/notes-trial.md) | One note judged clearly helpful on 7 November. | By 10 November no note was. The first was a chance finding on a small record. |
| [Thirty-three comparisons of one mechanism at a time](../../studies/2026-11/paired-mechanism-gates.md) | Mechanisms that passed the gate were described as improvements. | No learning mechanism has a measured behavioural benefit against a control. |
| [Skills made in sleep from what kept working](../../studies/2026-11/skills-from-what-worked.md) | Skills succeed in 214 of 227 runs. | Some of these ended on a condition that nothing had been done to meet. The count was grounded in results from 8 December on. |
| [The first experiment: no world hard enough and fit to live in](../../studies/2026-11/first-experiment-calibration.md) | Nobody died in the sparse worlds. | True of the development seed alone. In the poorest world 14 and 20 of 36 naive pawns died. |
| [The first experiment: no world hard enough and fit to live in](../../studies/2026-11/first-experiment-calibration.md) | With a hundredth of the food, bodies starved whatever they knew. | No experienced arm was run there. Only that naive minds and bodies without a mind starved was measured. |
| [When a body’s reflex acts and when it waits for the mind](../../studies/2026-11/when-a-reflex-acts.md) | A mind that begins under its line is never tended by its reflex, read as a fault. | With a mind that answers, a critical state is the mind’s to answer. A reflex comes at the alarm, or when no mind answers. |
| [How much food the land bears](../../studies/2026-12/land-and-need.md) | Food lay within 16 tiles of 99 % of the places pawns stood; the land could feed 2,300 times as many by hand. | Within 16 tiles of 85 %, for food a bare hand plucks and that does not sicken; 2,100 times. The first version mixed kinds of source and counted a season’s growth wrongly. |
| [Finding the food that sickened](../../studies/2026-12/sickness-and-blame.md) | A body blames the food it knows least. | It blames by evidence. The first rule had blamed every safe food and never the toxic one. |
| [The death of Borin](../../studies/2026-12/starvation-of-borin.md) | He starved among mushrooms his body had come to fear, not for want of food on the land. | True of the land and not of where he stood. |
| [Set down far from what they know](../../studies/2026-12/translocation-benchmark.md) | Proposed: 400 tiles, alone. | At 400 tiles the engine could reach known food for two pawns in six, so that distance tests the search. |
| [Walks the engine could not find](../../studies/2026-12/walk-reach.md) | Darian’s lost home may be truly cut off. | A way of 778 tiles exists. The search gave up before it came there. |
| [When knowing pays](../../studies/2026-12/when-knowing-pays.md) | Learning beats a fixed rule only where the world changes within a life. | It is favoured where experience is more reliable than what a body starts with is right, with or without change. |
| [A skill that succeeded by doing nothing](../../studies/2026-12/success-of-a-skill.md) | 279 successful uses. | 279 is a counter read before the repair, 282 the uses of its whole life, and the discounted evidence at that time stood at 225.2. None of them is a count of shelters. |
| [What the reward pays for](../../studies/2026-12/what-the-reward-pays-for.md) | About 83 % of the reward is novelty, read as a measure of what drives the pawns. | The shares are true and are shares of a sum. They do not say how far newness moves a choice. |
| [How much does what was learned weigh in a choice?](../../studies/2026-12/learned-value-in-the-choice.md) | A distance of 0.075 is an upper bound for what the learned worth does. | It is no bound, since parts can cancel. The comparable figure is 0.055, for everything beside System 1 and its temperature. |
| [Paying for novelty at the choice instead of in the reward](../../studies/2026-12/novelty-at-the-choice.md) | The stored worth of acts ranks a reliable act above a futile one in only 27 % of pairs. | Among acts done about equally often it is right in 84 %. The disorder comes from age: old, reliable acts are ranked below young, futile ones. |
| [Why old, reliable acts rank below young, futile ones](../../studies/2026-12/value-order-and-age.md) | 27 % right order, on 364 pairs. | 34 % on every row (1,579 pairs), and 84 % once the two acts are of an age. |
| [A rule about talk, credited by the walk to the talk](../../studies/2026-12/a-rule-credited-by-a-walk.md) | “What has worked for you when talking.” | Nothing had shown that it worked. |
| [Struck, and still choosing what to say](../../studies/2026-12/blow-and-reaction.md) | An attack that ends is a success. | Of 38 attacks kept, 26 had struck nobody. Success is a blow that landed. |
| [Two hundred revisions dreamed, one adopted](../../studies/2026-12/dreams-and-harness-revision.md) | A dream’s judge rewards exploration, so it refuses to explore less. And ours: dream and live guard judge by one bounded reward. | They judge by two objectives. A dream leaves newness out; the live guard reads it. |
| [One base, two draws: fresh ground and the price of shelter](../../studies/2026-12/fresh-ground-and-sowing.md) | Fresh ground lowers shelter by 7.9 points, stones kept. | Not seen on new seeds (+4.3, interval −4.3 to +12.8). |
| [How expectation and reward change with age](../../studies/2026-12/learning-curves.md) | Offline, expectations explain more with age. | They do worse than a constant at every age read, before and after the change. The change narrowed the gap. |
| [Who taught whom](../../studies/2026-12/social-learning-of-skills.md) | Fires that never happened were taught to others. | The false fires were learned by those whose hands made them and by those who watched. None passed by a lesson. |
| [What deliberation by a language model adds to a decision](../../studies/2026-12/worth-of-thought.md) | On 7 November: +0.06 for thought where deserved, and −0.11 ± 0.04 just below the bar. | Both came of a few dozen decisions. On the larger record both are near nought. |
