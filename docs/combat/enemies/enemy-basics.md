Enemies are spawned during combat encounters, and serve as an obstacle for the player to defeat or evade while navigating a [combat arena room](../../exploration/rooms/arenas.md).

## Enemy Stats

- Health
- Stun Resistance
- Stun Recovery
- Attack Delay
- Base Damage 
	 - If enemy has multiple attacks, each attack can have a modifier that applies to this base
- Move speed
- Preferred Minumum Range
	- The range at which the enemy prefers to position itself
- Aggression
	- Used for AI to determine delays between actions, or weights decision between advancing or retreating


## Stun

On of the primary ways the player can avoid taking damage is to keep enemies in a stunned state, using hit stun or parry stun.

### Hit Stun

When the player deals damage to an enemy, they take an amount of hitstun equivalent to the damage they took (modified by the player's [hitstun attribute](../character-stats.md)). While this hitstun value is greater than the enemy's stun resistance, the enemy cannot move or attack. Hitstun decays passively over time, based on the enemy's stun recovery.

### Parry Stun

When the player parries and enemy's attack, that enemy instantly takes an amount of hitstun equivalent to their stun resistance, causing them to be stunned for, at minimum, a short duration (depending on the player's melee damage).


## Ranged and Melee Attacks

The player may be able to find locations in a room where they can see enemies, but that the enemies are not able to reach the player. Additionally, the player may choose to 'kite' enemies, walking backwards while using their ranged attack. Since these are not desirable dynamics, each enemy should have a way to deal with these scenarios. This could be: ranged attacks, teleports, leaps, flight, etc.

By placing this requirement on enemies, we also increase the skill required to simply evade and flee from enemies. This will hopefully provide engaging gameplay when the player decides to [flee the room](../encounter-generation.md#fleeing-and-returning).

To incentivize parries, all enemies should have at least 1 parry-able melee attack.
