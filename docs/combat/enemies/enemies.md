Enemies are spawned during combat encounters, and serve as an obstacle for the player to defeat or evade while navigating the [combat arena room](../../exploration/rooms/arenas.md).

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


### Hit Stun

When the player deals damage to an enemy, they take an amount of hitstun equivalent to the damage they took. While this hitstun value is greater than the enemy's stun resistance, the enemy cannot move or attack. Hitstun decays passively over time, based on the enemy's stun recovery.

### Parry Stun

When the player parries

## Enemy Design Principles

- All enemies should have a way to deal with a player that is physically unreachable
- All enemies should pose some sort of threat in both melee and ranged combat

## Aggro

Be default, enemies do not know where the player is located, and do not actively search for them. If the player is detected, or the enemy sees another enemy that has detected the player, they become aggressive and begin to attack the player. While aggressive, the enemy tracks the player's location even if line-of-sight is broken.

## Detection

Enemies are able to detect the player based on sight, sound, and upon taking damage.

## Patrol

While not aggressive, enemies will passively follow [patrol paths](../../exploration/rooms/arenas.md#enemy-patrol-paths) present in the arena.

## Attack Queueing

To avoid completely overwhelming the player, only a limited number of enemies can attack the player at one time. If more than the configured number of enemies is currently shooting / swinging at the player at the same time, that enemy registers into the attack queue. The attack queue is a priority queue, sorted by distance to the player, meaning that enemies nearer to the player get to cut in line when they want to attack. If an enemy remains in the queue for too long, they continue with another behaviour rather than waiting forever.
