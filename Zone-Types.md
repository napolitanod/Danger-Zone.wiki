## Core Zone Type Form
each zone type is created using a core form. This form can be further extended by installing modules that Danger Zone integrates with (see readme). Below the core form options are discussed:

### Name
Name your zone type. This name will show throughout Foundry whenever a list of zone types are presented.

### Icon
Provide the icon for the zone type. This icon will show in zone type lists and in buttons that trigger this zone type. It is recommended to choose an icon that is square in dimension.

### Dimensions
Set the width and Height of the zone type effects. This defines the count of grid horizontally and vertically on the scene canvas that will be targeted when this zone type is triggered (note that the zones on the scenes will dictate where this zone type is placed within the zone. If a zone type's dimensions exceed a zone's dimensions then no lasting effects will be added and no tokens targeted.

### Apply Active Effect to Target
Add an active effect that will be transferred to any token targeted by this zone type. This button will launch the core's active effect form. Or use the trash to clear that effect from this zone type.

### Macro 
Choose a macro to execute at the time the zone type is triggered. See module integration in readme for additional features made available to you for the zone type macro if you have the Advanced Macros module installed.

### Audio
Plays the audio file at the set volume when the zone type is triggered. Include a delay to pause the audio file play from initiating for the given amount of milliseconds.

### Lasting Effect
This creates a tile on the scene in the targeted area. In order to generate, you must include a video or image file. If the file is an animation, set the loop option in order to play it in loop or not. 

By default the tile will be the same size as the zone type dimensions and will be positioned at the center of the target area. Use scale to apply a decimal modifier to increase or decrease the tile size. The delay pauses the creation of the tile for a given amount of milliseconds.

All tiles created include a Danger Zone flag. They may be cleared in bulk using the Clear Danger Zone Effects button in the Tile controls area or based on zone settings.