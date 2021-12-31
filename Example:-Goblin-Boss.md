This very danger uses the API to execute the dangerZone.triggerZone call, which can trigger a zone on the scene or any danger as a world zone. The API call is made within a macro, which here is called with the help of MidiQol OnUse macro embedded in the item. Here, a goblin boss instigates their cronies to do a better job. Features the Mutate, Token Effect, Token Says, and World Zone danger parts 


![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/examples/goblinBoss.gif)

## Form Configuration
![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/examples/exampleGoblinBoss.jpg)

## Macro
This is the full macro used to execute the danger from macro. Note in the above form layout I have set the source to be Goblin Boss and the Actor to be Goblin (so that only goblins are targeted). Because the danger is 0 width and 0 height tokens across the entire scene are targeted. Sources and targets can also directly be passed into the macro, bypassing Danger Zone targeting. 
````
dangerZone.triggerZone ("Goblin Boss Harass", '', {scope:'world'})
````

## Mutation Data
This example pulls from the example mutation data provided in Warpgate help: https://github.com/trioderegion/warpgate/wiki/Mutating-Goblin 

## Assets Used
* JB2A Patreon webm: modules/jb2a_patreon/Library/Generic/Impact/Impact_09_Regular_Green_400x400.webm
* Game-icons.net: sonic-shout.svg

## Modules Used
* Sequencer
* Token Says
* Warpgate