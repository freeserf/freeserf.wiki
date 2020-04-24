tlongstretch jan 20 2019 

Additional information in Issue #431

Current plan is to create a new class AI with all static functions that implements the logic I describe here:

![](https://user-images.githubusercontent.com/45954803/50936862-56afe380-1469-11e9-81d2-53ada7341095.png)
(this flowchart has a few bugs, I will update it at some point and include sending geologists)

  The AI does not need to persist any state as it is entirely rules based.  Along with this I want to implement the original game AI logic, or something that appears to behave the same, to maintain the game originality. 

To help develop the AI I have written a new overlay (like "g" debug grid overlay) that maintains a list of MapPos with an associated color to draw dots overlaying positions the AI is "thinking about".  Here's an example:

![](https://user-images.githubusercontent.com/45954803/51300101-a6bb1700-1a22-11e9-861b-34323db31e16.gif)

This list of marked positions does not need to persist through savegames and is cleared after every AI decision.  The AI loop runs in its own thread so the pace of the dot display can be changed using millisecond sleeps.  Threading was necessary for the grid overlay but may not be required otherwise.

2019 jan 22: added another pathfinding to AI overlay, you can see roads being built in "realtime" (slowed down enough to see).  Example (still image, gifs are hard): ![](https://i.imgur.com/ROd9frp.png)

After my core AI is working I will add Character personalities.  The personalities will be implemented by each character having offest to the min/max tuning settings that change behavior.  For example Kumpy Onefinger who "loves gold above all else" would have a weighted value for gold resources when calculating value of a position for attack.
 



tlongstretch apr 24 2020

My AI is nearly complete, though not perfect.  Building a highly efficient road system is quite difficult to code.  An experienced human player should reliably defeat the AI because the AI tends to get bottlenecked on food production and delivery to mines.  I'm going to keep looking for ways to revamp it.