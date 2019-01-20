tlongstretch jan 20 2019
this is deprecated.  it worked but moving on to proper implementation

tlongstretch jan 07 2019

Note - changes not submitted yet

### Working
* locate AI player's castle
* identify six "corner" points four tiles out from castle - south, southeast, northeast, north, northwest, southwest
* count trees and stones within three tiles of each corner
* starting from corner with most trees, try to place a sawmill
* connect sawmill to castle
* place two lumberjacks near corner with most trees
* connect lumberjacks to sawmill
* place a stonecutter near corner wiht most stones, connect to sawmill
* build two soldier huts as far from castle as possible, connect huts to castle

### In Progress
* error detection, currently making lots of blind assumptions.  Need to test placements
* add random pause between each building and road creation to act more human, instead of placing everything in one step

### Future
* improve road connection logic, if it is considerably shorter distance to create flag in existing road and join there instead of ultimate target, do so