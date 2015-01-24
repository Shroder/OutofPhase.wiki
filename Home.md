"Out of Phase" (possibly a temporary title) is a 2D cooperative puzzler. Players are inside a maze and their environments are similar, but not the same. There are slight differences that they must discover through observation and communication.


## Suggested Technology Stack
[Phaser.io](https://github.com/photonstorm/phaser) HTML5 game framework
Python for web support (w/ websockets)
DAME Tile Editor (Map editor)


## Goals
* Make game player on one computer where players can toggle between player 1 and player 2
* Add multiplayer support over the internet

#Schedule
Saturday Afternoon (By 3:00)
* Basic framework setup
* Rough draft of first room
    * Placeholder images
    * Tilemap created
* Player asset placeholder
* "Trigger" tiles placeholders (4-6)
* "Question" tile placeholder 

Saturday Night
* General story arc points made
* Have a working prototype of a single players view
    * View may be toggled to player 2
* Player can stand on a tile a get a dialogue display
* Player can push an object onto a specific tile to trigger an event

Sunday Morning
* Multiplayer communication layer
    * Websockets programming
    * Game invite mechansim

## Challenges
### Multiplayer
This will likely be the most challenging of all features, due to network latency and synchronization between two game states. 

**Key Points**
* There will need to be a server in the middle to route communication between two clients
* HTML5 Websockets will take care of connection and data transfer
* To keep things simple, only player position and simple event triggers can be sent between clients (opposed to entire game objects or state)
* Don't worry about hacking/cheating for now. We just need a working prototype

