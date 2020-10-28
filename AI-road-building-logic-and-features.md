# tiles, flags, and terrain cost
There are three factors in pathing:
1. distance in tiles - determines how long it takes a serf to move across the map
2. distance in flags - determines which route a serf or resource takes on the road network
3. terrain cost (tile height) - modifies how long a serf takes to move across the map, flatter is faster

# the original non-AI pathfinding
## original tile pathfinding 
For a given start and end position, the game begins a search starting from the END position and works backwards until it finds the START position or gives up.  It moves one outwards one tile at a time, always starting in the same direction (pretty sure, don't remember which direction though).  The new position is compared to the old one[s] to see if it is closer to the START position in terms of "straight line distance" (I think) in pixels (I think, might be in rows/columns), and it appears to factor in terrain cost/height in determining the best direction.  If an obstacle is hit, that position is marked as "closed" (bad).   Avoiding the closed paths results in the pathfinder walking around obstacles (roads, trees, stones, water, buildings, etc. etc).  It will eventually give up if a path cannot be found but I don't recall how far or long it goes before this happens.  If the START position is reached the solution is returned as a list of directions from END pos to START pos.  There must be some slight differences in how pathfinding is done when building roads versus serfs walking off-road, but I have only looked at the roadbuilding code. 
## original flag pathfinding
When a resource or serf is called for, the path it takes to the destination is determined solely by the number of flags in the path, completely ignoring the tile-length of the roads and their steepness.  I am not sure what happens if multiple paths have equal numbers of flags, I suspect it will always choose the same direction if this happens.  I do not understand this code at all, it uses a lot of bit-shifting math.

# AI pathfinding
## roadbuilding only
The AI uses its own pathfinding logic for road building only.  Serfs and Resources operate entirely by the original game logic.  
## affinity buildings
Certain buildings greatly benefit from being connected as closely as possible.  For example, connect Lumberjacks to Sawmills, connect Grain Farmers to Grain Mills, connect Bakers to Mines, etc.  There is a hardcoded table of building affinities.  Each building can have up to two affinity buildings.  If two exist, the AI will attempt to build its best road to *each one*.  If the no affinity building is found, or no affinity exists in the affinity table, the building will simply be connected to the nearest castle/warehouse.  Solo flags with no buildings will also be connected to the nearest castle/warehouse.
## the "best road" 
In general, the AI will try to build the road that results in the *best overall total route*, including the existing road system, from the start flag to the affinity building's flag.  The best route is determined by various weighted factors.  The most important factor is that new road length is disfavored while using existing roads is preferred.  
## AI tile pathfinding
When building new road segments, the AI uses the exact same logic as the main game except the AI searches *forwards*, from START to END, instead of in reverse (END to START) as the original game does.  This is primarily to easy road-splitting, but also makes it easier to draw the AI overlay showing road building search logic as it executes.
## AI flag pathfinding
The flag pathfinding is performed against the existing road network.  When a new flag (or new building's flag) is created it must terminate at some existing flag which is connected to the existing road network.  Which flag the new road terminates at is influenced by the distance from that flag to some *target position* which is usually the nearest castle, warehouse, or some "affinity building".  For 
## water roads
The AI does not consider water when building roads and will build water routes "accidentally".  This is actually a bug right now because Serfs cannot travel on water roads and so buildings connected by water roads will never be built!   This is rare because a single road cannot be on both land and water so it only ever happens when the start and end flags are right on the water.
