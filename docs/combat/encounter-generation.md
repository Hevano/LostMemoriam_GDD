When the player first enters a [combat arena room](../exploration/rooms/arenas.md), a combat encounter is generated that determines which enemies the player will face.

Each [combat arena](../exploration/rooms/arenas.md) has a fixed number of enemy spawn points, and an ordered list of combat encounters that determine which enemies should be placed at those spawn points, and how many.

### Combat Encounter Data

Each combat encounter contains the following data:  

- list of initial enemy spawns (enemy type, number appearing, and spawnpoint index)
- list of delayed enemy spawns (including enemy type, number appearing, spawnpoint index, and spawn trigger)
    - spawn triggers can be: over time, after clear, after enemy death

Encounter Data is modular, so the same encounter can be reused across multiple rooms.

### Stored Adrenaline

A room's stored [adrenaline](../combat/adrenaline.md), or the amount of adrenaline the player has previously gained in this room, increases the number of enemies that spawn at each spawn point. The "number appearing" stat of an enemy spawn is a range, with the actual number of enemies to spawn being randomly determined when the encounter is generated. With higher levels of adrenaline, the random number is weighted towards the higher end of that range.

## Clearing an Encounter

If a player eliminates all enemies in a room (and there are no enemies waiting to be spawned), that encounter is considered "cleared".

## Exit Conditions

Combat encounters are listed in a fixed order. The current encounter's data will be used to populate that room until it's configurable "exit condition" has been met. This will allow us to customize the way in which the difficulty increases over time.

Examples of exit conditions are:

- Encounter fully Cleared (the player has eliminated all enemies)
- Encounter spawned once (the player has entered the room once)
- Game event (Some special game event has occured)
- Random chance (Every time this encounter is populated, there is a random chance that it will be considered completed and move on to the next encounter)
- Stored Adrenaline level reached (once a certain amount of adrenaline has been stored in this room)
- CompositeAnd (contains 2 or more sub-completion criteria, and both have to be satisfied to progress)
- CompositeOr (contains 2 or more sub-completion criteria, and either can be satisfied to progress)
- Permenant (This encounter will never be considered completed)

## Fleeing and Returning

If a player exits a room through a [fog gate](../exploration/fog-gates.md) without clearing the encounter, the game records the list of enemies that were spawned and are still alive, and the status of any delayed enemy spawns. If a player re-enters the same room, there is a chance the encounter will be resumed. The chance is equal to:

 ```(the number of enemies left alive in that room) / (the total number of enemies, spawned and unspawned, in that room)```
 
 This means that if the player kills no enemies in a room, there is a 0% chance the encounter will be rerolled.

When an encounter is resumed, all spawned enemies are moved to their original spawn point. Any state or effects they had when the player exited the room are reset.