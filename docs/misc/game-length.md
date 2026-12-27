# Game Length

If we aim to have a 10hr long game, we should estimate the amount of content we need and how long that content will take to get through.


# Warning! Napkin Math!

## Key Findings
- In terms of game time, I am estimating 65% combat, 25% Exploration, 10% Dialogue

## Gameplay length
- With npcs 3 and 5 core memories each, and you deduce correctly 3/5 times, you need to encounter the same npc ~9.5 times. That's 28.5 trips to the safe room. If the game takes 10 hrs, that's ~21 mins between each safe room encounter.
- If the player meets each npc 10 times, and they have 3 conversation options per encounter, that's 90 misc conversations. Def a lot, and almost locks in that we shouldn't do 1 to 1 actor performance to dialogue line 


## **Map size**
- If players need to spend 21 minutes in between safe rooms, and they spend ~2 minutes per room, thats 19 minutes for exploration and combat 
    - With 3 arenas between rest areas, thats 6.3 minutes per room
	- This implies about 3-4 minutes of combat per arena. (60 seconds to explore the average room)
- That means 1 in 5 rooms should be a safe room (not quite).
- If each safe room is exactly 4 rooms from every other safe room, what does that look like?
	- This makes the map really big, which im not a fan of. I think we can say 3-4 combat areans between safe rooms.
	- With the 3-5 arenas in between safe rooms, I've prepared a layout with 24 combat arenas. That seems like a somewhat reasonable arena count.
	- If we have 3 weeks to do essentially 30 rooms total, we need to greybox ~1.5 rooms per day. Not terrible, especially if we have pre-production informing some guidelines about the rooms.
- We can reuse safe rooms, but what is a good ballpark estimate for the number we need. 6 seems like a good number to me, so that each character can be in 1 of 2 different safe rooms. With more characters, we would want to push that to 9 safe rooms probably.
- We can also make key items that lock resting in more central rooms until the key is found. I like this a lot

## Combat Implications
- How much time spent exploring vs. fighting
    - 28.5 * 3 = 85 rooms entered per playthrough
    - 24 rooms, so we enter a new room only 24 times
    - average of 6.5 mins spent per arena, totaling 552.5 mins in arenas
    - 24/85 = 0.28, 28% of arena encounters are new rooms
    - (the following logic is cooked, but hear me out)
    - 552.5 * 0.28 = 154.7 minutes spent exploring, a little over 2 hrs, which seems about right for 24 rooms
    - Implies an arena takes 6.4 minutes to explore completely
    - 552.5 - 154.7 = 397.8 minutes spent in combat
    - 397.8 / 85 = 6.68 mins of combat per arena
    - Assuming enemies take 20s on avg to defeat, each room needs an average of 20 enemies
        - In Doom 206, hell knights have 2000 hp, and the mg is 333 dps, pistol is 50 dps, so ttk between 6s and 40s
        - This 30s includes the time it takes to reach an enemy
        - There is also the time spent reloading / any potential missed shots
        -the player gains adrenaline by killing, so their dps will increase vs later enemies
        - Something like 20s might be a better ballpark
