The game will be too long to complete in a single sitting, and the [deadline](../core/victory-condition.md#deadline) means that players may want to return to an earlier save to change their decisions and complete the game faster. 

## Auto-Saves

Every time a player enters a room, a snapshot of their state in the previous room is saved.

## Save And Quit

While the player is not in combat, they have the option to "save and quit" which saves a snapshot of their current state and returns them to the main menu.

## Loading A Save

While in the main menu, the player has the option to load a save. All saves are displayed in chronological order. Saves are grouped by the player's progress towards the [deadline](../core/victory-condition.md#deadline), meaning each time the player dies or rests, a new save slot is generated.

### Alternative: No Rewinds

Optionally, we could prevent the player from loading any save except the most recent one. We could still keep the additional saves, and only allow the player to load those saves if they reach a game-over state from the [deadline](../core/victory-condition.md#deadline).