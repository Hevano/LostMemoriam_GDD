At fixed locations around the map (mostly in [hallways](../exploration/rooms/hallways.md) and [voids](../exploration/rooms/void.md)), floating text can appear for the player to read. This text represents the player character's internal monologue. These lines are used to convey the following information:

- hints about the story/world
- observations about the NPCs
- explanations or reminders about mechanics

Monologue lines are kept in a priority queue, and in-game events (dialogue, memory collection, combat, etc.) can add lines to the queue. Lines are pulled from the queue in order of priority, with ties being decided randomly. Each monologue line can only be displayed once per playthrough.

## Risks
This feature is highly experimental and super risky. It should be prototyped early and cut if it doesn't work. Some of the risks are:

- Low res / PSX filter could make the text unreadable
- Increases the scope of writing required
- There could be dissonance between what the player's thoughts are and what the player character's monologue is showing
- It could feel hand-holdy or clumsy