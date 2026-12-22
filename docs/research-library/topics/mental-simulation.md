# Imagination and learned predictions

*Can a pawn foresee what its acts will bring, and can that foresight be learned?*

## Short answer

Imagination foresees very well, because it is given the engine’s own laws: in 96.45 % of acts the outcome was among those imagined. That is given and not learned. What *is* learned is a small table each pawn keeps of what its own acts have come to. It foretells the next act well, and it does so far better when it goes on learning than when it is frozen: 0.198 bits of surprise an act against 1.273. This is the project’s first comparison of a learner with its own frozen self. No decision reads the table yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../figures/outcome-cells.dark.svg">
  <img alt="Left, horizontal bars of surprise in bits per act: 2.81 for the base rate, 0.79 for the act and tool, 0.58 with the kind of thing, 0.55 with the memory of the thing, 0.36 with the parts of untried acts. Right, a calibration plot of six bands of stated chance against the share that came; the lowest and highest bands lie on the diagonal and the middle ones below it: 0.79 stated, 0.64 came." src="../figures/outcome-cells.light.svg" width="720">
</picture>

**Reading.** The more precisely a prediction keeps the act, the thing and what that thing last gave, the fewer surprises are left. In the living world chances near nought and near one came true as stated, while those in between were set too high.

**Limit.** Most acts are repeats of acts already known, which makes them easy. These cells are the observer’s: no pawn reads them or decides by them, so nothing here is a benefit to a pawn.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../figures/learning-on-or-frozen.dark.svg">
  <img alt="Horizontal bars of bits an act: 1.27 for cells frozen on 10 December, 1.24 on 11 December, 0.39 on 13 December, 0.26 on 15 December, and 0.20 for cells that learned on." src="../figures/learning-on-or-frozen.light.svg" width="720">
</picture>

**Reading.** Over the same later acts, cells that kept learning were surprised by 0.20 bits an act and cells frozen five days earlier by 1.27. Most of that gap had closed in cells frozen two days before.

**Limit.** What was frozen is an observer’s model, not a pawn. The comparison shows that recent experience carries information about later acts, not that any behaviour improved. The error at acts the frozen cells had never met does most of the work.

## How strong is the evidence?

- The learned table was tested **in order**: each act was foretold before it was learned from.
- It is a finding about **prediction**. That a pawn who foresees better lives better has been looked for once and [not found](../studies/2026-11/one-expectation.md).

## Where findings disagree

Does a pawn come to expect what its acts bring? Its error falls by two thirds with age. So does the size of its rewards, by more. Measured against how much rewards vary, expectations are best between 31 and 63 game days of age and worst at the end.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../figures/learning-by-age.dark.svg">
  <img alt="Three line charts over age from 3 to 511 game days. Reward per outcome falls from 0.17 to 0.03. Absolute error of the expectation falls from 0.074 to 0.025. The share of the variation of rewards that expectations explain rises from 0.18 to a peak of 0.44 at 31 to 63 days, and falls to 0.06 at the oldest ages." src="../figures/learning-by-age.light.svg" width="720">
</picture>

**Reading.** The error of what a pawn expected fell to a third of its early size. Much of that fall belongs to the rewards, which shrank by more: measured against how much rewards vary, expectations were best between 31 and 63 game days of age and at the oldest ages were hardly better than a constant guess.

**Limit.** A falling error alone is no proof of learning. The rules, the models and the reward’s own counts changed during these lives, and no pawn lived without learning to compare with.

- The forecast used in the decision nearly ended injuries offline, and [futile acts rose](../studies/2026-11/foresight-in-the-decision.md) in two worlds of three.
- When the table is very sure it is a little too sure: of forecasts stated at 0.792, 0.635 came true.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../figures/imagination-in-life.dark.svg">
  <img alt="Horizontal bars for ten pawns showing the share of acts foreseen, from 94.7 to 99.3 percent, with misses split into the law pictured otherwise, work whose progress could not be seen, and others’ doings." src="../figures/imagination-in-life.light.svg" width="720">
</picture>

**Reading.** Imagination held the outcome that came in 94 to 99 of 100 acts. What it misses is mostly how the laws apply to a thing whose condition the pawn could not see.

**Limit.** Imagination runs the engine’s own laws on what the pawn knows, so this measures how much a pawn can see, not physics it has learned. An outcome counts as foreseen when any of sixteen draws came to it.

## What is not known

- Whether a learned model would help a choice.
- How a pawn could come to hold a *condition*, such as rain. The lesson is [in its record](../studies/2026-12/a-condition-from-evidence.md) and nowhere in its mind. See [Sylvaren and the rain](../cases/sylvaren-and-the-rain.md).

## Studies

| Study | What it found | Evidence | Direction |
| --- | --- | --- | --- |
| [How expectation and reward change with age](../studies/2026-12/learning-curves.md) | The error fell to a third of its early size while the rewards shrank to a sixth. Measured against how much rewards vary, expectations were best between 31 and 63 game days of age, which is five to ten real days, and at the oldest ages hardly beat a constant guess. | Working | ? uncertain |
| [A first model of outcomes, learned from a pawn’s own record](../studies/2026-12/learned-outcome-model.md) | A pawn’s own past acts foretell what its next chosen act will come to. Over the same later acts, cells that went on learning were surprised by 0.198 bits an act, and the same cells frozen five days before by 1.273. It is the project’s first comparison of learning with a frozen self. | Working | ▲ benefit |
| [Imagination held against the world](../studies/2026-12/foresight-of-the-hands.md) | In 96 of 100 acts the outcome was among those imagined. The misses are mostly of a law applied to something whose condition could not be seen. | Working | ▲ benefit |
| [Two hundred revisions dreamed, one adopted](../studies/2026-12/dreams-and-harness-revision.md) | One revision has been adopted, on 4 November, under an estimator later found too noisy to trust. Since the estimator was repaired nothing has cleared the margin: the changes proposed are about ten times too small. | Working | = no measurable difference |
| [Can a condition be learned from a pawn’s own record?](../studies/2026-12/a-condition-from-evidence.md) | The record holds the lesson and a small learner can find it. No pawn has this learner today, so rain is still not among the reasons a pawn’s own cells can give. | Not shown | ▲ benefit |
| [A roof of logs that gives way, one of branches that stands](../studies/2026-12/log-or-branch.md) | Today a pawn sees one option for logs and branches alike and always takes the log. With a record per kind the scene is solved, by a rule at once and by sampling more slowly and with room to change its mind. | Not shown | ▲ benefit |
| [When knowing pays](../studies/2026-12/when-knowing-pays.md) | Where food stands in sight from nearly everywhere, knowing its place has little to win. The world as built leaves learning little room for the finding of food and water. For what acts afford, what stuffs are like and what a food does to a body the question is open. | Not shown | does not compare |
| [Finding the food that sickened](../studies/2026-12/sickness-and-blame.md) | The rule found every recorded cause and left the staple foods below one half. Pawns were sickened by the same mushroom again all the same, mostly in meals they decided on. | Working | ◆ mixed |
| [Learning again when the world changes its level](../studies/2026-11/relearning-after-a-change.md) | With all of history counted as noise only the first change was followed quickly. With forgetting every change is. | Working | ▲ benefit |
| [One expectation for choosing and for learning](../studies/2026-11/one-expectation.md) | Expectations came to explain far more of what happened, and pawns earned the same. Better prediction of the present reward is not yet better living. | Working | = no measurable difference |
| [What an act is foreseen to earn, weighed in the decision](../studies/2026-11/foresight-in-the-decision.md) | The forecast erred a third as much as the learned value and injuries nearly vanished. Futile acts rose in two worlds of three. | Helpful | ▲ benefit |
