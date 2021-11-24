Zones are added to scenes and define how and where the zone influences the scene.

## Configuring the Danger Zone

* Title - give the zone a title that helps you identify it. The title, along with the trigger name, will display on hover over zone buttons that are displayed in the scene navigation.
* Type - assign the zone to a zone type. The zone type drives the effects that occur in the zone.
* Dimensions - set the start and end pixel locations of the zone within the map. All grid points within the boundaries defined are considered part of the zone. Use the picker button to assist in selecting the zone dimensions. Also set the bottom and top range for depth. If bottom and top are the same (e.g. if both are set to 0) then the depth is infinite.
* Bleed - check this box if you want zone types with areas greater than 1 x 1 to exceed the dimensions of the zone when it comes to selecting the location of zone effects. Otherwise, the zone type effects will be constrained to invoke fully within the zone boundaries. If NOT enabled, for each unit above one that the zone type area extends, the possible number of grid rows or columns that can be selected is reduced by 1. Given that, when bleed is enabled, each grid unit has an equal likelihood chance of being targeted when a zone triggers, not enabling the bleed for zone type areas > 1 will result in squares closer to the center having a higher likelihood of being included in the target area. To illustrate this, think of a chess board where you are placing a post-it note and where the note cannot exceed the edges of the board. Those squares that are located in the corners of the board have only 1 position where the post-it note can cover them, while those closer to the center may be covered with multiple note positions. See the 'Locations Outside of Zone Boundary' section below for more information regarding how bleed impacts zone effects and targeting.

* Trigger - see [Triggers](../Triggers)
* Randomize - see [Triggers](../Triggers)
* Loop Count - set the number of times the zone will execute a danger when it is triggered.
* Likelihood - see [Triggers](../Triggers)
* Choose Location - if enabled, location will not be chosen randomly in the zone when the zone triggers. Instead, the GM will be prompted to choose the location. See the section below on 'Locations Outside of Zone Boundary'

* Disposition - limit the tokens that can be targeted by this zone to a friendly, neutral or hostile.
* Actor - limit the tokens that can be targeted by this zone to those represented by the selected actor.
* Target All Tokens in Targeted Area - if enabled, all tokens in the area targeted when the zone triggers will be considered targets of applicable effects. Otherwise only one token is selected at random.
* Always Hits a Token - if enabled, confines the randomness of zone effects so that each time the zone triggers it will always select a location that has at least one token in it.

* Replace Lasting Effect - when this zone triggers, determine what it does with existing Danger Zone lasting effects (i.e. tiles). This occurs with the first zone likelihood that succeeds and only once per zone trigger, regardless of the number of loops.
   * Retain Existing Effects - all lasting effects are retained
   * Clear Effects With This Trigger - lasting effects that were created by a zone that has a trigger that matches this zone's trigger will be deleted.
   * Clear Effects With This Zone Type - same as above but for zone types that match this zone's zone type.
   * Clear Effects Of This Zone - same as above, but only for lasting effects previously created by this zone.
   * Clear All Lasting Effects - clears all lasting effects.
* Replace Ambient Light - similar to 'Replace Lasting Effect', but for the ambient lighting.
* Replace Walls - similar to 'Replace Lasting Effect', but for walls.
* Flavor - if text is entered here, it will output to chat message when the zone is triggered.  This occurs with the first zone likelihood that succeeds and only once per zone trigger, regardless of the number of loops.
* Active - use this to enabled or disable a zone. Only active zones can trigger. For non-manually triggered zones, this can also be toggled from the scene navigation.

### Locations Outside of Zone Boundary
In some cases a zone may target a location outside of the defined boundary dimensions. This can occur if:
1. the GM chooses the location of the zone effects on trigger.
2. the zone bleed is activated and the zone type has an area greater than 1 grid unit wide by 1 grid unit high.
When this occurs, all effects will generate as normal in that location, however, any effects that target a token will only target those tokens that are located within the zone boundaries.

### Excluding Locations Inside of Zone Boundary
Though the initial zone boundary is rectangular, you may exclude portions of the zone interior, such as walls or areas that are not under the effect of any dangers. There are 2 ways to do this:
1. Create a drawing in the area that you wish to block and add your 'Block Zone Tag' (from the Danger Zone settings) as that drawing's text label (text can be set to translucent). Note that the full rectangular boundary of the drawing will be used. Irregular drawings are not supported.
2. Install Tagger module and tag objects in the zone. Objects tagged in such a way will exclude that area from the zone. If lights are tagged, the light's radius is excluded. If tokens are tagged, then the excluded area follows the token. Each segment of a wall must be tagged if you wish to exclude that area where the wall is located.