# Code changes to support AI
## new classes and functions
### ai.cc
AI main logic loop. Each AI player has an associated AI class object.  This object starts a loop that executes the entire AI logic endlessly.  The AI logic is mostly represented by this diagram:  <insert link>

### ai_util.cc
AI functions called by multiple AI logic steps.  Finding positions, sorting, counting resources, build roads.  These are all (mostly?) static functions not within the scope of the AI object (?)

### ai_pathfinder.cc
Additional pathfinding logic to support more complex road placement.  There are two types of pathfinding in the game: tile paths and flag paths.  I could not understand how the game performs flag pathfinding, ex. how to direct resources/serfs to shortest (by flag count) route.  I used Pyrdacor's .net freeserf code as a template to build a hybrid pathfinder that finds paths to flags, and then traces flags to buildings/inventories and counts all the tiles and flags along each route.

### ai_roadbuilder.cc
Class for storing information about a road search.  Any time the AI plans to create a road, a temporary RoadBuilder object is created to store the source flag, target flag, potential new paths to a an existing flag, and tile & flag distance from existing flags back to the target flag.  

## updates to existing code to support AI execution
### interface.cc
* triggers AI startup when game-init dialog is closed
### game.cc?
### more
### more
## updates to existing code to support AI (and non-AI) debugging
### freeserf.cc
* file stream logging to support console output logging on Windows which does not have a native console (as far as I can tell)
### more
### more


# AI initialization & shutdown
## overview
When an AI is needed, a new AI object is created inside a new thread.  The AI thread runs independent of the main game and other AI threads and uses mutex locking when operating on shared resources.  The AI is paused if the game is paused, but not instantaneously.  It only pauses at the start of the next loop.  The AI threads are terminated when the game exits, but again not until the start of the next loop so there may be some delay exiting the game.  Also, all AI threads are terminated if any AI player has a boatbuilder.  This is a debugging hack to easily stop the AI without extra keypress code.  There is no trigger to manually start/restart the AI at this time, nor to stop/start an individual AI thread.
## on new game creation
The AI objects/threads are created when the new game dialog is closed.  If the AI is created on game creation it causes problems because a random game is created on Freeserf startup which would result in AI running on a game that hasn't yet begun and will be destroyed when a "real game" is created by the human player.  