This zone is located within a blighted glade which, unfortunate for our heroes, happens to heal any token in the zone which is a grass blight. The zone is set to trigger manually with a 93% likelihood, so I can trigger whenever I want from the scene navbar. The danger linked to the zone generates a video healing effect across the entire zone (the danger's width & height is set to 0 so the dimensions matche the zone's and the zone's bleed is set to unchecked). 

Note that this also shows the zone and danger depth in action. The zone targets only those tokens at elevation 0-3 that are glass blights. The danger's depth is similarly set to 3, so the grass blight on the scene that is at elevation outside of 0-3 is not targeted. Thematically, their roots are not in the soil.

Also shown here is the GM whispered message during zone execution, which passes some zone workflow data back to the gm. This can be optionally toggled on within the Danger Zone configuration.

![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/glade2.gif)

## Form Configuration
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/exampleHealingGlade.jpg" width="1200px">

## Assets Used
* JB2A Patreon webm: HealingAbility_02_Regular_GreenOrange_Loop_600x600.webm
* Game-icons.net: high-grass.svg
* Czepeku: Map
* Eugene's Workshop & Forgotten Adventures: the various tokens

## Module Integration
* Sequencer (for executing the video on the canvas)
* MidiQol (for healing workflow)

