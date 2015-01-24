## Tilesets
### Solid Tiles
Tiles described as solid are tiles that cannot be passed through by the player and by other solid tiles (maybe some exceptions)

There should be a layer comprised of solid tiles that represents the boundaries a player is constrained within.  This represents the playable area

### Phased Tiles
These are tiles that will look or act differently between players. Properties/values should follow a naming convention so it can be easily scripted.

Example 1:
Tile is only visible and solid for player 1. Player 2 does not see or collide with tile.
visible: player_1
solid: player_1

Example 2:
Tile can only be moved by player 2.
moveable: player_2


### Trigger/Event Tiles
**Summary**

These tiles contain a function property and a trigger condition property. When the condition is met, the function from the tile is run. 

This tiles could be the floor, a wall, or even a tile that represents an object.

Examples:
* A tile can produce a dialogue when the player is touching the tile.
* A tile object that opens a door when the player is next to it (facing it) and the player presses a button

**Tile Properties**

condition (string) - Name of function that will return true or false depending on whether condition is met
fire(string) - Name of function when conditions are met

**Function**

Condition will accept an array of objects interacting with the tile. For example, player is touching and they have pressed a button or another tile has been pushed on top of this tile.

The fire function is what manipulates other tiles so the player can proceed in the game. This function can accept no arguments (very specific to an event) or be abstracted where, for example, it accepts a target that it is meant to manipulate. This target should be included in the tile properties.

### Pushable Tiles
This is a tile the player collides with. When they collide, the tile moves in that direction by a certain distance.

This tile is restricted by the bounds of other solid tiles.

