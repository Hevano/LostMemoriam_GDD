The game map consists of a series of rooms connected by [hallways](./rooms/hallways.md). Connected rooms and hallways are seperated by [fog gates](./fog-gates.md).

Since the map will be dynamically loaded one room at a time, the layout and orientation of the rooms does not have to make physical sense, i.e. there can be infinite loops, rooms that would overlap each other if they happen to be loaded at the same time.

In the case of rooms that have an open roof, the skybox and out-of-area props should be tailored to fit the theme of that specific room.

### Landmarks

To aid in navigation, landmarks that are visible from multiple rooms can be used. The main landmarks are placed at the center of the map, and at the edge of the map in each of the cardinal directions. This will form a pseudo compass, allowing the player to orient themselves.

## Sample Map Layout

The below example could be further refined by detailing which areas correspond to which character(s), what the theme for each room should be, the estimated difficulty level of combat in each room, and the location of any [void rooms](./rooms/void.md).

![Map Layout](../images/BasicMapLayout.png)


## Layout Principles

Since [rest stops](./rooms/rest-stops.md) are checkpoints that allow the player to recover, they should be spaced out. As a rule of thumb, each of them should be seperated by at least 3 [combat arenas](./rooms/arenas.md).

The map features several loops as a way for the player to explore alternative routes if they find a room with an encounter that is too difficult for them to face.
