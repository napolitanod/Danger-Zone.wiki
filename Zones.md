Zones are added to scenes and define how and where the zone influences the scene.

## Configuring the Danger Zone
Zones are created within scenes. Access the zone form by doing one of the following:
* In scene configuration form, click the 'Zones' button in the header. This opens a list of zones on the scene.
* Right click scene name and select 'Configure Zones' from context menu. This opens a list of zones on the scene.
* Right click a zone button that is displayed on the scene. This will open the form for that zone. Does not work for zones that are grouped under the random button.
* Note that **world zones** must be configured from within the danger itself. If a world zone is configured from a scene (by right clicking the button for that world zone) you can save a copy of the world zone to the scene with scene specific configurations.

### Zone Basics
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneBasics.JPG"  height="250px">

* **Title** - give the zone a title that helps you identify it. 
  * The title, along with the trigger name, will display on hover over zone buttons that are displayed in the scene navigation.
* **Danger** - assign the zone to a danger. The danger defines the effects that occur in the zone.
* **Active** - use this to enabled or disable a zone. Only active zones can trigger. For non-manually triggered zones, this can also be toggled from the scene navigation.
* **Flavor** - if text is entered here, it will output to chat message when the zone is triggered.  
  * This occurs with the first zone likelihood that succeeds and only once per zone trigger, regardless of the number of loops.

### Zone Dimensions
> Settings that define the zone width, height and depth dimensions within the scene.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneDimensions.JPG"  height="350px">

* **Dimensions** - set the start and end pixel locations of the zone within the map. 
  * All grid points within the boundaries defined are considered part of the zone. 
  * Use the picker button to assist in selecting the zone dimensions. Also set the bottom and top range for depth. 
  * If bottom and top are the same (e.g. if both are set to 0) then the depth is infinite.

* **Bleed** - check this box if you want zone types with areas greater than 1 x 1 to exceed the dimensions of the zone when it comes to selecting the location of zone effects. Otherwise, the zone type effects will be constrained to invoke fully within the zone boundaries. 
  * If NOT enabled, for each unit above one that the zone type area extends, the possible number of grid rows or columns that can be selected is reduced by 1. Given that, when bleed is enabled, each grid unit has an equal likelihood chance of being targeted when a zone triggers, not enabling the bleed for zone type areas > 1 will result in squares closer to the center having a higher likelihood of being included in the target area. To illustrate this, think of a chess board where you are placing a post-it note and where the note cannot exceed the edges of the board. Those squares that are located in the corners of the board have only 1 position where the post-it note can cover them, while those closer to the center may be covered with multiple note positions. See the 'Locations Outside of Zone Boundary' section below for more information regarding how bleed impacts zone effects and targeting.
* **Stretch** - affixes the top or bottom location so that danger targeting depth may vary within the other dimension while remaining set in the fixed dimension. 
  * For example, if 'Descend from Sky' is selected, then only the bottom of the danger within the zone will vary. Tokens at or above that elevation will all be targeted even if the danger itself doesn't have infinite depth.
  * Useful for effects such as lava leaping up from the ground (where the lava projective would pass through everything between the ground level and the top of its arc) or lightning striking from above (where lightning would pass through everything between the point of impact and above)

### Zone Trigger
> Define what triggers the zone and how many times it executes its danger on trigger.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneTrigger.JPG"  height="300px">

* **Trigger** - see [Triggers](./Triggers)
* **Combatant is in zone** - Displayed for combat event triggers. See [Triggers](./Triggers)
* **Randomize** - see [Triggers](./Triggers)
* **Likelihood** - see [Triggers](./Triggers)
* **Loop Count** - set the number of times the zone will execute a danger when it is triggered.
* **Loop Operation** - configure how each loop is triggered in relation to the trigger 'Delay Start'.
  * **Sequential**: Delay is applied before each trigger in the loop and each triggered effect is waited to complete until the next loop trigger is generated.
  * **Staggered**: Delay is applied separately on each trigger in the loop (randomized delay is calculated for each loop) and all loops are triggered together.
  * **Together**: Delay is applied once directly after the first trigger then all loops are triggered at the same time.
* **Delay Start** - Delay the start of the danger effects. If the number differs between the provided minimum and maximum then the final delay will be randomly generated within the range between the two.
  * Random delay is particularly useful if the trigger is looped in order to give a more organic feel to each danger.

### Zone Source
> Settings that define the sources for zones. Sources typically represent in concept the cause of the danger effect, such as a boss monster, cannon, or volcano. Some danger parts include configurations that can tie into zone sources.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneSource2.JPG"  height="300px">

* **Source Area** - optionally associate a placeable on the scene with the zone with the possibility of influence zone behavior.
  * No source area defined - there is no source area in this zone.
  * Grids containing danger created placeables (requires Tagger module) - any space on the canvas that contains a tile, wall or light that was created by the danger is considered part of the source area (define the danger in the dropdown that appears beneath this).
  * Grids containing danger created tiles - any space on the canvas that contains a tile that was created by a danger is considered part of the source area (define the danger in the dropdown that appears beneath this)
  * Grids containing tagged placeables - any space on the canvas that contains a tile, token, wall, drawing or light that has the given tag is considered part of the source area (requires Tagger, though can be done with drawing text if you don't have Tagger module).
  * Grids containing source actor - any space on the canvas that contains a token that matches source actor is considered part of the source area 
  * Grids containing zone created placeables (requires Tagger module) - any space on the canvas that contains a tile, wall or light that was created by the zone is considered part of the source area (define the zone in the dropdown that appears beneath this). World zones are not supported.
  * Grids containing zone created tiles - any space on the canvas that contains a tile that was created by the zone is considered part of the source area (define the zone in the dropdown that appears beneath this). World zones are not supported.
* **Source Actor** - optionally associate an actor to this zone, making it the source actor. Various danger parts may associate to the source actor in determining how they affect the zone on trigger. The source actor may also impact when and if the zone triggers. Source actors tend to be things like boss monsters, main villains, or lair monsters.
* **Quantity:** set a minimum and maximum value for how many sources will be involved within a zone trigger. If the number of sources on the scene are greater than the range set, then the sources included in zone danger effects will be randomly selected from the total pool consisting of a number that is randomly generated from between the quantity min and max.
* **Trigger influence** - 
  * Zone triggers regardless of source - this means source has no influence on the zone trigger.
  * Zone only triggers if source on scene - at least one token related to the source actor must be on the scene or one source area must be on the scene in order for the zone to trigger.
  * Only source can trigger zone - essentially the zone is dormant until the source triggers it. How this works varies based on trigger. It has no effect on manual triggers or those generated by the API. For movement and aura, only source actor movement will trigger the zone. For combat based triggers, the source actor must be in combat as a combatant and, with turn-based triggers, it must be the source actor's starting or ending turn.
* **Targeting Influence** - the zone source area may influence where the zone can target. The common use of this setting is to make the dimensions of the zone change over time, possibly based on another zone within the scene (for example, a spreading fire that only spreads from other fire spaces).
  * Do not target based on source area - zone source area does not influence targeting
  * Adjacent to source area - the zone dimensions for targeting becomes restricted to only those grid spaces adjacent to the source area.
  * In source area - the zone dimensions for targeting becomes restricted to only those grid spaces within the source area.
  * In or adjacent to source area - the zone dimensions for targeting becomes restricted to only those grid spaces adjacent to or within the source area.

### Zone Target
> Settings that control how the zone targets tokens
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneTarget2.JPG"  height="300px">

* **Disposition** - limit the tokens that can be targeted by this zone to a friendly, neutral or hostile.
* **Exclude if Condition/Effect** - limit the tokens that can be targeted by this zone to those that do not have one of the listed conditions or effects.
  * Use the exact name of the condition or effect and separate each with a pipe '|'.
  * Some game systems may not make condition or effect names available within the data as expected.
* **Actor** - limit the tokens that can be targeted by this zone to those represented by the selected actor.
* **Choose Location** - if enabled, location will not be chosen randomly in the zone when the zone triggers. Instead, the GM will be prompted to choose the location. See the section below on 'Locations Outside of Zone Boundary'
* **Skip Elevation Prompt** - if enabled and 'Choose Location' is enabled, this will suppress the prompt to enter an elevation when zone is triggered. The elevation will default to 0.
* **Danger Targets All Tokens** - if enabled, all tokens in the area targeted when the zone triggers will be considered targets of applicable effects. Otherwise only one token is selected at random.
* **Always Hits a Token** - if enabled, confines the randomness of zone effects so that each time the zone triggers it will always select a location that has at least one token in it.
* **Target Current Combatant** - for combat scoped triggers, have the zone target the current combatant when the zone triggers.

### Zone Clear
> Options for clearing existing danger zone created placeables and effects when the zone triggers.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneClear2.JPG"  height="280px">

* **Replace Lasting Effect** - when this zone triggers, determine what it does with existing Danger Zone lasting effects (i.e. tiles). This occurs with the first zone likelihood that succeeds and only once per zone trigger, regardless of the number of loops.
   * Retain Existing Effects - all lasting effects are retained
   * Clear Effects With This Trigger - lasting effects that were created by a zone that has a trigger that matches this zone's trigger will be deleted.
   * Clear Effects With This Zone Type - same as above but for zone types that match this zone's zone type.
   * Clear Effects Of This Zone - same as above, but only for lasting effects previously created by this zone.
   * Clear All Lasting Effects - clears all lasting effects.
* **Replace Ambient Light** - similar to 'Replace Lasting Effect', but for the ambient lighting.
* **Replace Sounds** - similar to 'Replace Lasting Effect', but for sounds.
* **Replace Walls** - similar to 'Replace Lasting Effect', but for walls.
* **Replace Weather** - similar to 'Replace Lasting Effect', but for weather.

### Zone Extend
> Add additional zones or dangers that will be interacted with when this zone triggers.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/zoneExtends.JPG"  height="280px">

* **Zone:** select that scene zone, world zone or danger that is to be interacted with.
* **Sequencing:** set if the interaction with this extension occurs before the zone triggers, after the zone completes it's trigger workflow, or at the same time the zone triggers. 
* **Interaction:** choose how the zone interacts with this extension - activates it, deactivates it, toggles activation, or triggers it.
* **Likelihood:** set a likelihood that must be met for this extension to be interacted within on zone trigger.
* **Do Once:** if the zone that this zone extends from has multiple loops on trigger, checking this box will ensure that this extension is only interacted with once.

## Converting a World Zone into a Scene Zone
A danger can be configured to include a world zone danger part. This makes it so that the danger can be triggered from any scene without it requiring scene configuration. A world zone can be easily copied to a scene for local customization. By right clicking on the world zone's trigger button within the active scene that you want to copy the world zone to, this will pop open a zone form that can be configured and, if submitted, will create a local scene copy of that world zone. 

## Copying a World Zone to a Different Scene
A copy button is available from within a scene's zone configuration form. Clicking this button will launch the copy dialog which can be used to copy a zone over to the scene from another scene. All zone settings are copied except for the zone dimensions, which are set to the new scene's dimensions.

### Locations Outside of Zone Boundary
In some cases a zone may target a location outside of the defined boundary dimensions. This can occur if:
1. the GM chooses the location of the zone effects on trigger.
2. the zone bleed is activated and the zone type has an area greater than 1 grid unit wide by 1 grid unit high.
When this occurs, all effects will generate as normal in that location, however, any effects that target a token will only target those tokens that are located within the zone boundaries.

### Excluding Locations Inside of Zone Boundary
Though the initial zone boundary is rectangular, you may exclude portions of the zone interior, such as walls or areas that are not under the effect of any dangers. There are 2 ways to do this:
1. Create a drawing in the area that you wish to block and add your 'Block Zone Tag' (from the Danger Zone settings) as that drawing's text label (text can be set to translucent). Note that the full rectangular boundary of the drawing will be used. Irregular drawings are not supported.
2. Install Tagger module and tag objects in the zone. Objects tagged in such a way will exclude that area from the zone. If lights are tagged, the light's radius is excluded. If tokens are tagged, then the excluded area follows the token. Each segment of a wall must be tagged if you wish to exclude that area where the wall is located.