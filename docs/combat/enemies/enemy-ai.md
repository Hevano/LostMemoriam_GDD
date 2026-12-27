To reduce scope, enemy AI for all types should stick as closely as possible to this single system.

## States

An enemy can be either patrolling, aggressive, and investigating. Enemies are in patrolling state when they spawn, and can move to aggressive or investigating state based on stimulus.

### Patrolling

While patrolling, enemies will passively follow [patrol paths](../../exploration/rooms/arenas.md#enemy-patrol-paths) present in the arena.

### Aggressive

While aggressive, the enemy tracks the player's location even if line-of-sight is broken.

### Investigating

If the enemy hears a sound nearby, they will stop their patrol and move to the location of the sound. If they do not detect the player after 3-5 seconds, they will return to their patrol.

### Detection

Enemies are able to detect the player based on sight, and upon taking damage. Additionally, if the enemy sees another enemy that is aggressive, they become aggressive as well.

## Attack Queueing

To avoid completely overwhelming the player, only a limited number of enemies can attack the player at one time. If more than the configured number of enemies is currently shooting / swinging at the player at the same time, that enemy registers into the attack queue. The attack queue is a priority queue, sorted by distance to the player, meaning that enemies nearer to the player get to cut in line when they want to attack. If an enemy remains in the queue for too long, they continue with another behaviour rather than waiting forever.

## Behaviours and Desired Dynamics

- Back up when the player is on high adrenaline, and rush in when player is on low adrenaline
	- Desired dynamic: When the player builds adrenaline, they will feel strong, and their enemies will react "intelligently" by respecting that strength and backing off
	- Desired dynamic: when the player drops adrenaline by casting a spell, the remaining enemies will surge forward

- Charge towards the character when the enemy has a lot of nearby allies, and try to flank when there are only a few
	- Desired dynamic: A wave of enemies will charge the player, the player picks a few of them off, then the rest scatter

- Enemies should react with increased aggression if they see a player start to pick up a memory or walk through a gate
    - Desired dynamic: the player should be cautious when attempting either of the above
