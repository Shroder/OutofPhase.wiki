## Tilesets
### Solid Tiles
Tiles described as solid are tiles that cannot be passed through by the player and by other solid tiles (maybe some exceptions)

There should be a layer comprised of solid tiles that represents the boundaries a player is constrained within.  This represents the playable area


### Trigger/Event Tiles
These tiles contain a function property and a trigger condition property. When the condition is met, the function from the tile is run. 

This tiles could be the floor, a wall, or even a tile that represents an object.

Examples:
* A tile can produce a dialogue when the player is touching the tile.
* A tile object that opens a door when the player is next to it (facing it) and the player presses a button

### Pushable Tiles
This is a tile the player collides with. When they collide, the tile moves in that direction by a certain distance.

This tile is restricted by the bounds of other solid tiles.


