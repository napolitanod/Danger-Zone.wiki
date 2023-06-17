> Adds a tile to the targeted location.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/LastingEffectPart3.JPG" height="450">

* **Tile Image or Video:** the file path to the .webm, .png or other image that will display in the tile.
* **Randomize Wildcard Image:** check this box to have the image selected randomized based on the file path provided (the file path must make use of at least one wildcard operator). Allows for varying the image displayed for the lasting effect.
* **Effect Scale:** by default the tile will be scaled to the same size as the danger dimensions. This allows for it to be scaled larger or smaller than the danger. 
* **Foundry Tile Configuration Options:** see Foundry VTT documentation for how these settings impact tiles.
  1. **Loop Video** 
  2. **Z-Index**
  3. **Tile Opacity**
  4. **Hidden**
  5. **Is Overhead?**
  6. **Is Roof?**
  7. **Occlusion Mode**
  8. **Occlusion Alpha**
* **Location Offset:** by default, the center of a tile is positioned in the center of the target location. An offset can be used to adjust the placement from the center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Add additional variation by setting a mirror, which sometimes can flip the position of the placement of the tile in relation to center and offset and can sometimes or always mirror the tile image.
* **Delay Start:** delays the creation of the tile on the scene for the given amount of milliseconds after the zone triggers.
* **Tile Tag:** (requires Tagger module) adds the given tag to the tile. Useful for setting up tiles with your zone exclusion tag so that the danger does not generate in the same spot.
  

## Monk's Active Tiles Integration
> the lasting effect danger part includes additional options if you have Monk's Active Tiles installed.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/LastingEffectPartMonks.JPG" height="500">

* **Run Macro** and **Macro Args:** set the tile to use Monk's Active Tile macro action. Ssee Monk's Active Tiles documentation for how these settings impact the macro behavior.
* **Add Token Teleportation:** tap into Monk's Active Effects teleport trigger. The tile teleportation destination will be another random location in the zone.
  * **Twin Tiles:** creates a second tile in the zone with the same settings as the lasting effect which also teleports. The lasting effect and this new tile will teleport between each other.
  * **Delete Source Token, Pan Screen on Teleport, Avoid Others at Destination:** see Monk's Active Tiles documentation for how these settings impact the teleport behavior.