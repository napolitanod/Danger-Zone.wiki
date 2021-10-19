This zone is located within a blighted glade which, unfortunate for our heroes, happens to heal any token in the zone which is a grass blight. The zone is set to trigger manually with a 93% likelihood, so I can trigger whenever I want from the scene navbar. The danger linked to the zone generates a video healing effect across the entire zone (the danger's width & height matches the zone's and bleed is set to unchecked). I've added a macro that intakes the result of the triggered danger zone and which applies healing, using a MidiQol api, on all of the tokens targeted by the danger zone.

Note that this also shows the zone and danger depth in action. The zone targets only those tokens at elevation 0 that are glass blights. The danger's depth is similarly set to 1 unit, so the grass blight on the scene that is at elevation 2 is not targeted. Thematically, their roots are not in the soil.

Also shown here is the GM whispered message during zone execution, which passes some zone workflow data back to the gm. This can be optionally toggled on within the Danger Zone configuration.

![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/glade2.gif)

## Form Configuration
![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/HealingGladeConfig.jpg)

## Assets Used
* JB2A Patreon webm: HealingAbility_02_Regular_GreenOrange_Loop_600x600.webm
* Game-icons.net: high-grass.svg
* Czepeku: Map
* Eugene's Workshop & Forgotten Adventures: the various tokens

## Module Integration
* Advanced Macros (for passing the arguments from Danger Zone into the macro)
* Sequencer (for executing the video on the canvas)
* MidiQol (not required, but made writing the macro easier)

## Macro
let tokens = args[0].targets;
let damageRoll = new Roll(\`2d4\`).roll();
new MidiQOL.DamageOnlyWorkflow(null, null, damageRoll.total, "healing", tokens, damageRoll, {flavor: 'Grass blights with their roots in the ground are healed ' + damageRoll.result +' hp'})

