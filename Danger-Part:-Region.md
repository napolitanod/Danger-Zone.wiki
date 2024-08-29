> Adds a region to the targeted location.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/RegionPartMain.jpg" height="650">

* **Enable Region:** toggles the creation of a region by the danger. 
* **Region Scale:** by default the region will be scaled to the same size as the danger dimensions. This allows for it to be scaled larger or smaller than the danger. 
* **Foundry Region Configuration Options:** see Foundry VTT documentation for how these settings impact tiles.
  1. **Name** 
  2. **Color**
  3. **Visibility**
  4. **Shape**
  5. **Is a Hole**
* **Location Offset:** by default, the center of a region is positioned in the center of the target location. An offset can be used to adjust the placement from the center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Add additional variation by setting a mirror, which sometimes can flip the position of the placement of the tile in relation to center and offset and can sometimes or always mirror the tile image.
* **Delay Start:** delays the creation of the region on the scene for the given amount of milliseconds after the zone triggers.
* **Tile Tag:** (requires Tagger module) adds the given tag to the region. 


<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/RegionPartBehaviors.jpg" height="650">
  
This tab adds behaviors to the created region. See Foundry VTT documentation for each of these respective behaviors. Below are fields that are unique to Danger Zone:
### Teleport
* **Twin Regions:** this will create 2 regions - one in the targeted area and the second in a random area within the zone. These regions will be set to teleport to and from each other.
