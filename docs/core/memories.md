*Memories function as spells, with adrenaline acting as mana / magic points.*
# Combat Mechanics
- Each memory has an adrenaline cost to activate
- When activated, they apply a temporary buff or execute a special attack
- Memories drop on player death, leave a darksouls style blood puddle
- Activating a memory N amount of times makes the memory gain the "cherished" status
	- this increases the rewards for giving it to the correct npc
- There are 10 slots for memories
- Each memory can be equipped by pressing keys 0-9
- While equipped, memory can be evoked (cast)
# Exploration Mechanics
- While holding at least one memory, the player has access to a "Mental map" that shows all rooms they have already been to
- Similar to bloodborne's insight mechanic, certain map props are only visible to the player when they have a certain amount of memories currently held.
- Memories can randomly spawn when an arena is populated, but there can also be fixed spawnpoints in certain rooms for certain memories
	- This allows us to tie a memory to a location if it makes narrative sense
- Memories are picked up like powerups in packman, walk into them and feel you your absorbing them.

# Deduction Mechanics
- Goal of the game: return all of at least one NPCs memories to them, which reveals how to exit the fog
- Per NPC encounter, if a player offers an incorrect memory, they can offer no more memories until they encounter an NPC next.
- Giving an NPC a memory grants a permanent stat boost.
	- cherished memories grant larger boosts
- Giving an NPC a memory boosts your "affinity" with them
	- First memory unlocks their name
	- Second memory unlocks more dialogue
	- Third memory reveals (on the mental map) the areas the NPC could potentially spawn in
	- Fourth memory shows on the mental map exactly where that NPC will spawn next
# Examples
- *Memory names should always be written in the form of the event, while avoiding nouns that explicitly reference it is an event taking place.*
- *Memory names should be in present tense.*
- Brush with mortality
	- Executes enemies on low HP percentage
- Violent Solution
  - Adds bloodborne health recovery
- Bloody good time
- Pressure Cooker
- Crumble under pressure
- Love unrequited
  - Target enemy, gain bonus adrenaline from them, ends when they hit you, or if you hit them
- Cast as the villain
- Bitter farewell
- perfect is the enemy of the good: "increased damage from criticals, but heal from non-criticals"
- Thrill of Being Known
- Brief Stardom
	- bebop beam then a debuff
- Ego Challenge
- Regrettable Outburst
- Pang of Guilt
- Beautiful Breakdown
- Clash of ideals
- Swallow Bitter Tears
- String of Disasters
- Perpetuate violence
- Bring to the Brink
- Trauma Bond
- Cast Away Hope
- Unfamiliar Reflection
	- Parries + Reflects damage
- Thrown to the wolves
- Restless Night
- Blaze the Trail: Dash past enemies and leave a fiery trail
- Stonewall
- Caution to the wind
- Instant Connection
- Sudden Absence
- Unwelcome Ordeal
- Show of Force

# Methodology
- We can brainstorm a bunch of memory ideas and then survey which ones ppl find the most relatable

# Memory Effects
It's gonna be pretty key to provide a modular system for implementing memories, since there are a lot we will need to implement.  

- Cone
- Beam
- Projectile
- Explosive Burst
- Dash Through enemies
- Damage Over Time