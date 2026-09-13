Arenas are rooms populated with [enemies](../../combat/enemies/enemies.md), where [memories](../../core/memories.md) and [items](../items.md) can be collected. The enemies, memories, and items that spawn in a room depend on [enconter generation](../../combat/encounter-generation.md).

## Enemy Patrol Paths

Patrol paths are (invisible) spline loops that are placed around the room, and used to suggest paths for enemies to patrol. After spawning, enemies can look for and follow these routes throughout the room, in either forward or reverse. Arenas can have 1 or more patrol path per room.

## Enemy Spawn Locations

Enemy spawn locations that are used in [encounter generation](../../combat/encounter-generation.md) to place enemies when the player enters the room, and to spawn them later as the encounter progresses. Each arena has exactly 10 different enemy spawn locations.

## Drop Locations

Drop locations are points where items and memories can spawn.

## Room Design Guidelines

Rooms should be a mix of open areas with a few chokepoints to force the player into proximity with enemies.