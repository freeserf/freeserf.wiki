tlongstretch jan 07 2018

Note - changes not submitted yet

### Working
* locate AI player's castle
* identify six "corner" points four tiles out from castle - south, southeast, northeast, north, northwest, southwest
* count trees within three tiles of each corner
* starting from corner with most trees, try to place a sawmill
* connect sawmill to castle
* place two lumberjacks near corner with most trees
* connect lumberjacks to sawmill
* build two soldier huts as far from castle as possible, connect huts to castle

### In Progress
* error detection, currently making lots of blind assumptions.  Need to test placements

### Future
* improve road connection logic, if it is considerably shorter distance to create flag in existing road and join there instead of ultimate target, do so