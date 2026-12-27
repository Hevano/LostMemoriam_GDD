## Attributes

Each of the following is an attribute that is modified by the character's stats. All attributes range from 0 to 1, and are applied as modifiers to formulas.

- Base Damage Modifer
- Melee Damage Modifier
- Ranged Damage Modifier
- Crit Damage Modifier
- Counterhit Damage Modifier
- Spell Damage Modifier
- Melee Hitstun - duration hit enemies are unable to act
- Ranged Hitstun - duration hit enemies are unable to act
- Projectile Speed
- Ranged Attack Speed - duration it takes to execute a ranged attack
- Melee Attack Speed - duration it takes to execute a melee attack
- Reload Speed

<br>


- Adrenaline Maximum - maximum amount of adrenaline that can be accumulated
- Adrenaline Decay - rate adrenaline decays over time
- Adrenaline sight gain - rate adrenaline rises from looking at enemies
- Adrenaline offense gain - rate adrenaline rises from dealing damage
- Adrenaline defense gain - rate adrenaline rises from taking damage

<br>

- Damage Resist - reduces incoming damage by a percentage
- Health - Amount of damage that can be taken to each health bar

<br>

- Move speed
- Jump force
- Recall Speed - rate memories can be picked up
- Fog speed - rate a fog gate can be moved through

## Stats

The above attributes are grouped into 10 different stats. Each stat has a rank from 0-8, and the player begins with 1 in each stat. The amount an attribute is increased / decreased by a stat change is calculated from a custom curve per attribute. This means that if a stat effects 2 attributes, a given increase in rank for that stat may benefit one attribute more than the other. This can allow us to tune the rank increases so they feel more significant.

The stats are organized as follows:

Athletics
- Move speed
- Jump force
- Melee Attack Speed - duration it takes to execute a melee attack

Finesse
- Reload Speed
- Crit Damage Modifier

Temper
- Base Damage Modifier
- Adrenaline Maximum - maximum amount of adrenaline that can be accumulated

Balance
- Adrenaline Decay - rate adrenaline decays over time
- Ranged Damage Modifier

Empathy
- Health - Amount of damage that can be taken to each health bar
- Adrenaline defense gain - rate adrenaline rises from taking damage
- Recall Speed - rate memories can be picked up

Motivation
- Fog speed - rate a fog gate can be moved through
- Projectile Speed
- Ranged Attack Speed - duration it takes to execute a ranged attack

Insight
- Adrenaline sight gain - rate adrenaline rises from looking at enemies
- Counterhit Damage Modifier

Comprehension
- Spell Damage Modifier
- Melee Hitstun - duration hit enemies are unable to act

Caution
- Damage Resist - reduces incoming damage by a percentage
- Ranged Hitstun - duration hit enemies are unable to act

Confidence
- Melee Damage Modifier
- Adrenaline offense gain - rate adrenaline rises from dealing damage

## Stat Bonuses And Penalties

The player can recieve permenant stat bonuses as a reward for [memory deduction](../dialogue/memory-deduction.md). Stat bonuses are also granted from healing [trauma](../combat/trauma.md).  

The player receives stat penalties while under the effect of a trauma condition. Trauma reduces a stat by 1 rank, and increases the stat by 1 rank when increased. This 2-rank swing should feel very noticeable to the player. 



