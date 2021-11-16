## Core Danger Form
each danger is created using a core form. This form can be further extended by installing modules that Danger Zone integrates with (see readme). Below the core form options are discussed:

### Danger Name
Name your danger. This name will show throughout Foundry whenever a list of dangers are presented.

### Icon
Provide the icon for the danger. This icon will show in danger lists and in buttons that trigger this danger. It is recommended to choose an icon that is square in dimension.

### Dimensions
Set the width and Height of the danger effects. This defines the count of grid units horizontally and vertically as well as the depth in z/elevation units on the scene canvas that will be targeted when this danger is triggered (note that the zones on the scenes will dictate where this danger is placed within the zone). If a danger's dimensions exceed a zone's dimensions then no lasting effects will be added and no tokens targeted. Note, a depth of 0 indicates a danger of depth that equals the zone's depth and, if the zone has infinite depth, the danger's depth is ignored.

### Apply Active Effect to Target
Add an active effect that will be transferred to any token targeted by this danger. This button will launch the core's active effect form. Or use the trash to clear that effect from this danger.

### Macro 
Choose a macro to execute at the time the danger is triggered. See module integration in readme for additional features made available to you for the danger macro if you have the Advanced Macros module installed.

### Audio
Plays the audio file at the set volume when the danger is triggered. Include a delay to pause the audio file play from initiating for the given amount of milliseconds.

### Ambient Local Light
Adds a local ambient light to the center of the targeted area. In order to generate you must specify a dim or bright light radius. If a lasting effect is generated also, then this light will be placed immediately after that tile is created. If Tagger module is active in your world then you can add a tag to the light that is created.

### Lasting Effect
This creates a tile on the scene in the targeted area. In order to generate, you must include a video or image file. If the file is an animation, set the loop option in order to play it in loop or not. If Tagger module is active in your world then you can add a tag to the light that is created.

By default the tile will be the same size as the danger dimensions and will be positioned at the center of the target area. Use scale to apply a decimal modifier to increase or decrease the tile size. The delay pauses the creation of the tile for a given amount of milliseconds.

All tiles created include a Danger Zone flag. They may be cleared in bulk using the Clear Danger Zone Effects button in the Tile controls area or based on zone settings.