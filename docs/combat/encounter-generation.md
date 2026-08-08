- each combat arena has a fixed number of enemy spawn points, and a list of combat encounters that determine which enemies should be placed at those spawn points, and how many.
- a room's stored adrenaline increases the number of enemies that spawn at each spawn point.

### Combat Encounter Data

Each combat encounter contains the following data:  

- list of initial enemy spawns, including enemy type, number appearing, and spawnpoint index
- list of delayed enemy spawns, including enemy type, number appearing, spawnpoint index, and spawn trigger
    - spawn triggers can be: over time, after clear, after enemy death

## Clearing an Encounter

If a player eliminates all enemies in a room, that encounter is considered "cleared".

## Exit Conditions

- Combat encounters are listed in a fixed order, and once populated, an encounter remains until it's configurable completion condition has been met.
- Examples of completion conditions are:
    - Encounter fully Cleared (the player has eliminated all enemies)
    - Encounter spawned once (the player has entered the room once)
    - Game event (Some special game event has occured)
    - Random chance (Every time this encounter is populated, there is a random chance that it will be considered completed and move on to the next encounter)
    - Permenant (This encounter will never be considered completed)


## Fleeing and Returning

If a player exits a room without clearing the encounter, the list of enemies that were spawned and are still alive, and the status of any delayed enemy spawns. If a player re-enters the same room, there is a chance the encounter will be resumed. The chance is equal to (the number of enemies left alive in that room) / (the total number of enemies, spawned and unspawned, in that room). This means that if the player kills no enemies in a room, there is a 0% chance the encounter will be rerolled.

When an encounter is resumed, all spawned enemies are moved to their original spawn point. Any state or effects they had when the player exited the room is reset.