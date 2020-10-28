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
In general, the AI will try to build the road that results in the *best overall total route, including the existing road system, from the start flag to the affinity building's flag*.  The best route is determined by various weighted factors.  The most important factor is that new road length is disfavored while using existing roads is preferred.  Note that the AI does *not* consider tile cost/road height when evaluating "best road" solutions.  Simply because I don't think it matters all that much so I didn't feel like coding it, and because the new road segments constructed as potential solutions to each nearby flag do consider terrain cost/height (I think?)
## AI tile pathfinding
When building new road segments, the AI uses the exact same logic as the main game except for two things:
1.  AI searches *forwards*, from START to END, instead of in reverse (END to START) as the original game does.  This is primarily to easy road-splitting, but also makes it easier to draw the AI overlay showing road building search logic as it executes.
2.  The initial direction chosen is random.  This avoids a problem I had seen where the AI fails to build a road in a skinny corridor with obstacles on either side because it only tries one direction and ends up tracing back over itself and cannot find the routes that do work.
## road splitting
While tile pathfinding, if an existing road is encountered where no flag exists, and a flag could be built there, the position is stored as a potential new road solution for flag pathfinding.  If creating a new flag would result in the best route, it will be done and the road will terminate on this new flag.  It is very common for AI roads to terminate this way.
## nearby flags
Tile pathfinding is performed against a list of potential end flags.  Rather than considering the best overall route for every single flag in the realm, the AI will determine the halfway point between the start flag and target/affinity flag, and look for flags in the area around that halfway point.  The search circle is fairly large so when the start and target flags are close together it is effectively the same a circle around the start flag.  However if the target flag is far away it will result in only flags in that target's general direction being considered.  If a tile-path can be found to any of these flags they will be scored, and any potential new flags that could be placed along encountered roads (see above 'road-splitting') are added to this list.
## AI flag pathfinding
The flag pathfinding is performed against the list of potential end flags that the start flag could terminate at (see 'nearby flags').  The flag pathfinding is essentially the same method used to do tile searches.
## water roads
The AI does not consider water when building roads and will build water routes "accidentally".  This is actually a bug right now because Serfs cannot travel on water roads and so buildings connected by water roads will never be built!   This is rare because a single road cannot be on both land and water so it only ever happens when the start and end flags are right on the water.
