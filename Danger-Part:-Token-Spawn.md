> Creates a portal in of the targeted area and then spawns new new tokens within the center. **(Warpgate supported through Foundry VTT 11. Foundry VTT 12+ Requires Portal module)**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/tokenSpawnPart3.JPG" height="300">

* **Name:** enter the name of the actor to spawn a token of from this world. Or enter the name of a rollable table that holds a list of actors to generate a token randomly from.
* **Is Rollable Table:** check this if the name entered in 'Name' is for a rollable table.
* **Number to Spawn:** set the total number of tokens to generate. If more than one is spawned then tokens will fill out around the target area as opposed to all within the same grid.
* **Portal Color** tint the color of the portal.
* **Range** set the radius of the portal. If left blank, the radius will be equal to the danger's width or height, whichever is greater, multiplied by the scene's distance.
* **Is Mutation Target:** check this if the danger includes a Mutation danger part and it is your intent that that mutation is applied to the spawned tokens. Note that sequentially you must set the delays for each danger part so that the spawn occurs before the mutation. (this option currently not available in Foundry VTT 12).
* **Delay Start:** delays the portal from appearing for the given amount of milliseconds after the zone triggers.
* **Token Spawn Delay:** delays the token spawn for the given amount of milliseconds after the portal appears.
* **Tag:** (requires the Tagger module). Add a tag to the token that is created. Useful in order to do things like set your zone exclusion tag on the token.