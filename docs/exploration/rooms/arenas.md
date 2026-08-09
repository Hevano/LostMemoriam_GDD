Arenas are rooms populated with [enemies](../../combat/enemies/enemies.md), where [memories](../../core/memories.md) and [items](../items.md) can be collected.

- Commonly contain combat encounters, though not guaranteed
- Can contain items or memories, which can be picked up during or after combat
- There are some fixed item/memory placements, but there are also random drops that have a chance to refresh after a room is restocked
- Each arena should contain exactly 10 spawnpoints so the procedural combat encounter system can spawn enemies correctly
- Within an arena, there are a number of enemy starting points and spawner points
	- Starting points have 0 to 1 enemies spawned right before the player enters.
	- Spawner points spawn enemies after a duration, up to some limit of number of enemies spawned.
	- The number and type of enemy spawns is influenced by room difficulty score, which can be increased by the adrenaline that was gained in this room previously
- The player is able to leave any room without killing any enemies, but taking damage while attempting to use a fog gate resets the players progress
- If a player leaves a room without killing all enemies in it, there is a chance for it be repopulated with different enemies when they enter later
	- The chance = # killed enemies / Total enemies spawned
	- The previous encounter is only discarded when the player actually enters the room, so passing nearby this room will not cause the above roll to be continually executed.
- Verticality in level design: Only very minimal verticality to reduce complexity of level design.
	- Minimal number of surfaces that can be jumped up on
	- The occasional ladder