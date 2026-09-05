[Memories](../core/memories.md) can be found as orbs of energy floating in [combat arenas](../exploration/rooms/arenas.md).

## Memory Spawns

Memories have a chance to spawn when an encounter is [generated or cleared](../combat/encounter-generation.md). The set of memories that can spawn in a specific room is configurable, so we can tie one or more memories to a specific location for narrative reasons. For example, we can set a room to only spawn memories owned by a specific character. Once a memory has been collected, it is excluded from the set of memories that can spawn.

Memories that spawn when an encounter is generated are placed randomly in one of 10 drop locations placed in the [arena](../exploration/rooms/arenas.md). Memories that spawn when an encounter is cleared are dropped from the last enemy to be killed.

Memories can also be hand-placed for pacing reasons (immediately after the tutorial, for example). If a memory spawns and is collected while an identical hand-placed memory exists in the world, that hand-placed memory is randomly swapped with another from the list of all memories.

## Absorbing Memories

To collect a memory that the player has found, they just need to walk into it. While walking into it, there is a force of resistance that is applied to the character that slows their move speed and extends the time it takes to collect a memory. The strength of the force is increased based on how much [adrenaline](../combat/adrenaline.md) the player has, and [adrenaline](../combat/adrenaline.md) is slowly drained while the player is under the effect of the force.

If the player is hit while absorbing a memory, they are launched away from the memory, reseting their progress towards collecting it.