# Current State of the AI
Each AI player will start automatically for any non-human characters when a game starts.  He will place his castle in any random spot that has a minimum level of trees & stones.  He will start expanding his borders and building economy buildings appropriate for the resources he has on hand, which is determined by his resource level at game start.  He will create knights, manage knight occupation levels, build missing tools, send geologists, etc.  He will build his economy until he has all the necessary buildings near his castle, and then will start building warehouses and the same economy buildings near each warehouse.  Once a bit of gold-morale is gained he will start attacking any nearby players according to a very rudimentary attack logic. 

# Platform compatibility
I have only built and tested the AI on Windows 7 64bit using Visual Studio 2015/2017.  I intend to test it on linux, and eventually move development to linux.  I do not like windows but there is no Visual Studio for linux and I am really relying on it as a crutch because I do not have any C/C++ experience.

# Stability
The game with AI is reasonably stable, but if left running long enough will usually crash.  I have started many games with 4x AI players set to high speed and left running for hours.  Sometimes the players will have expanded to cover the whole map and have lots of gold and knights.  Sometimes it crashes for various reasons.  I've run it overnight a couple times.  I have an auto-save function I was using to help debugging, I am thinking it would be wise to make it on by default.  I haven't seen any crash bugs lately that will re-trigger after a game save/load, they seem to be mostly timing bugs related to non-threadsafe actions plus some pre-existing problems with iterator invalidation that already tracked as Freeserf Issues.

# Code changes to support AI
## all-new classes and functions
### ai.cc
AI main logic loop. Each AI player has an associated AI class object.  This object starts a loop that executes the entire AI logic endlessly (with some pauses between loops).  The AI logic is mostly represented by this diagram (which is somewhat outdated):  ![](https://user-images.githubusercontent.com/45954803/50936862-56afe380-1469-11e9-81d2-53ada7341095.png)

### ai_util.cc
AI functions called by multiple AI logic steps.  Finding positions, sorting, counting resources, build roads.  These are all (mostly?) static functions not within the scope of the AI object (?)

### ai_pathfinder.cc
Additional pathfinding logic to support more complex road placement.  There are two types of pathfinding in the game: tile paths and flag paths.  I could not understand how the game performs flag pathfinding, ex. how to direct resources/serfs to shortest (by flag count) route.  I used Pyrdacor's 'freeserf.net' FlagSearch code as a template to build a hybrid pathfinder that finds paths to flags, and then traces flags to buildings/inventories and counts all the tiles and flags along each route.

### ai_roadbuilder.cc
Class for storing information about a road search.  Any time the AI plans to create a road, a temporary RoadBuilder object is created to store the source flag, target flag, potential new paths to a an existing flag, and tile & flag distance from existing flags back to the target flag.  

### lookup.h
mostly used for fetching the pretty string names of enums for debug logging, but also has some AI object definitions

## updates to existing freeserf code to support AI execution
### building.cc
* bug work-arounds, converted some Exceptions to warnings to avert crash
### flag.h
* added is_connected function
* added comments explaining more about how Flag data works
* added call_transporter function so AI can access it to work around missing transporter bug
### flag.cc
* added is_connected function
* some bug workaround for src2->search_dir issue?
### game.h
* moved typedef Collection<Flag, 5000> Flags from Game:: protected to... global?  outside class.  So AI can use.  Hack.
* include mutex
* various functions to get/set/start/stop AI and its pointers & mutex
* function to get game speed
* function to get flags collection
### game.cc
* include set
* add mutex
* ai lock/unlock bools and thread counts
* mutex locking around many functions
* some bug work-arounds for various update_ functions, should be replaced with proper fixes 
### game-init.cc
* include thread, crono
* workaround for players3+4 not full initialized  https://github.com/freeserf/freeserf/issues/465
* added code to cleanup AI threads when game/AI exiting
### freeserf.cc
* include fstream for console file logging
* redirect cout to console log file
* trigger AI startup on saved-game load
### interface.h
* includes ai.h
* declares ai_ptr array for tracking AI objects
* get_ai_ptr function so Viewport can get AI pointer for AI Overlay view
### interface.cc
* includes thread, ai, lookup for starting and logging AI 
* triggers AI startup when game-init dialog is closed
* new Interface::initialize_AI function
* updates to update_map_cursor_pos to support clicking on serfs to show their status text in AI Overlay
* add 'y' button trigger to enable AI Overlay view
* add 'w' button to enable seasonal weather grapfics (INCOMPLETE - disable this)
### map.h
* added extended_spiral_pos_pattern to allow larger spiral searches
* added warning when calling original spiral_pos_pattern over its 295 offset limit
### map.cc
* support for extended spiral pattern
* comment dump of original spiral pattern
### map-geometry.h
* added RANDOM-START cycle directions function used by AI
### mission.h
* added function to set player color (to work around players3+4 not full initialized  https://github.com/freeserf/freeserf/issues/465)
* added function to get player's character name, ex "Kumpy Onefinger", for logging
### mission.cc
* added set_color call to work around players3+4 not full initialized  https://github.com/freeserf/freeserf/issues/465
### player.cc
* mutex-wrapping around knight spawn_serf calls
### serf.h
* added get_walking_dest function (to assist debugging?)
* moved is_waiting bool from protected to public for stuck serf detection.  THIS MIGHT NOT BE NEEDED ANYMORE - CHECK
### viewport.h
* added LayerAI for AI Overlay 
* added various weather-graphics functions  (INCOMPLETE - disable this)
* new function draw_ai_grid_overlay
### viewport.cc
* ai overlay functions and click-to-show-status-of-a-serf on overlay


## bug workarounds
I encountered many crash bugs along the way, some of which are Freeserf bugs and some are with my added code.  In some places I changed Exceptions to Warnings to avoid crashing, or made slight changes to the game code to fix the issues.  There are some bug conditions that the AI simply deals with, such as calling out missing transporters or "booting" stuck serfs by changing their Serf::State

# AI initialization & shutdown
## overview
When an AI is needed, a new AI object is created inside a new thread.  AI threads will be created for any players with "AI faces" which are the non-human Characters with faces 1-11.  The Human players 11&12 will not result in AI being created.  The AI thread runs independent of the main game and other AI threads and uses mutex locking when operating on shared resources.  The AI is paused if the game is paused, but not instantaneously.  It only pauses at the start of the next loop.  The AI threads are terminated when the game exits, but again not until the start of the next loop so there may be some delay exiting the game.  Also, all AI threads are terminated if any AI player has a boatbuilder.  This is a debugging hack to easily stop the AI without extra keypress code.  There is no trigger to manually start/restart the AI at this time, nor to stop/start an individual AI thread.
## on new game creation
The AI objects/threads are created when the new game dialog is closed.  If the AI is created on game creation it causes problems because a random game is created on Freeserf startup which would result in AI running on a game that hasn't yet begun and will be destroyed when a "real game" is created by the human player.  
## on game load
If a savegame is loaded, AI players will be created as the game is loaded. 

# AI interaction and debugging
## "assisting" the AI player manually
There is nothing stopping the game player from using the 'j' key to switch to AI players and performing player actions while the AI runs.  You can add/remove buildings and roads, click through the inventory screens and such.  However, creating/destroying roads or buildings will often cause the game to crash if performed with the AI is iterating over something.  To safely do this, wait until the AI is sleeping at the start of a new loop.
## AI Overlay
Press 'y' to show the AI overlay which displays any *active* debugging MapPos colored marker dots, road tracing lines, serf status text, plus some status information about the player, game speed, clicked-on-position.  
## AI logging
Each AI thread logs to a separate file named ai_Player#.  However for reasons I haven't yet figured out the Player0 log is merged with the console_out.log.  I don't understand the logging code so I haven't bothered trying to fix it yet.  This separate logging is mainly done because the logging is not thread safe and does not get flushed with each write, causing lines to be merged and making it partly unreadable.  It could be made thread safe but I don't know how.  If many debug log messages are written and logging level is set to print them all, it can cause a major performance impact!
## switching between Human and AI using savegame/load
To test various scenarios, you can change the 'face' in a text savegame file to 1-11 to make it an AI, and 12/13 to make it non-AI.  This makes it easier to craft specific kingdom layouts then letting the AI take over


# Notes
## AI obeys the same rules as non-AI players
Except for a couple of bug-workarounds, the AI player is not treated any differently than a non-AI player and does not cheat.  The underlying game rules are entirely the same.  The AI player only performs the same game actions that any player can, and operates only on knowledge available from looking at the map.  It has no real advantage over a normal player and should lose to an experienced player.  
## AI Characters have no unique personalities yet
The original game claims to have different personalities for the various AI characters.  In my experience playing the original game, these differences are not noticeable except that some attack more often than others.  I would like to add character personalities at some point.
## The AI difficulty slider does nothing
My AI can handle low resource starts far better than in the original game.  However it likely is somewhat hamstrung by low birth rate, at least to  a player that knows how to handle that.  The best way to adjust difficulty of an AI player would be give them additional starting resources.  I will add additional difficulty features at some point.
## The AI does not use the geologist mineral estimates to place castle
I have always felt this is cheating, I don't ever use this when I place my castle as a human player.
## randomization
The AI executes nearly all operations according to a fixed pattern, however there are a few places where randomized results occur.  Some functions that search around an area use a random start direction.  Some position lists may be shuffled before iteration.  Also, because the AI logic is run in threads separate from the game itself, the time that various actions take to execute affect when other actions are triggered.  Because of these factors you will not always get the same result when loading a saved game repeatedly.  It is probably possible to have the AI use the same random seed as the game does, but it would still be randomized a bit by the timing differences.