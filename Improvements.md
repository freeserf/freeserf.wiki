# Improvements

## Suggested improvements

* [[Upgrade messages box]]
* [[Add new shortcut]]
* [[Autosave ON/OFF]]
* [[Report losses]]
* [[Per-building statistics]]: Show chart in building box of the amount of resources generated over time by the building.
* [[Stonecutter climbing from any direction]]: Stonecutter will be able to climb a stone from any direction (or at least from two different directions) such that a building cannot easily block a stock so that the stonecutter can't climb it.
* [[Show building coverage]]: Show which area of the map a building influences, e.g. which area a forester will go to plant new trees; which area a mine will gather resources from; which area a military building will influence and so on. Sketch in [#242](https://github.com/freeserf/freeserf/pull/242).
* Eliminate burning animation when deleting a building that was never started (still a white X or square)
* Directly specify a tool builder build queue instead of using ratios.  Micromanaging the tool builder on low-resource starts is practically a mini-game
* Civilian->knight ratio slider never seemed to work right in the original game.  Essentially once you have enough unemployed serfs you want all serfs to become knights as soon as sword/shield is available without having to manually convert them
* Show what borders would look like after deleting a military building.  Often you want to replace a hut with a tower/garrison but you have to guess where the borders will be redrawn when you delete the old building, sometimes unexpectedly leading to burning of important buildings

## Implemented improvements

* [Seamless Zooming](https://github.com/freeserf/freeserf/wiki/Seamless-zooming)
* Serfs move aside instead of walking through each other on roads