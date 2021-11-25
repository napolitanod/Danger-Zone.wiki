This zone introduces a pit into the map which is triggered by token movement using the Aura trigger. The idea behind this zone is that the area has random sinkholes that open up when body weight is applied to it. The danger creates the entangle visual effect and 4 walls around the target area and adds an active effect that implements the prone condition. It then triggers a macro to force saving throws by all tokens targeted within the pit, dealing full damage to those that fail and moving their elevation to the bottom of the pit.

![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/pit.gif)

## Form Configuration
![](https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/pitConfig.JPEG)

## Assets Used
* JB2A Patreon webm: Entangle_01_Yellow_400x400.webm
* Game-icons.net: earth-split.svg
* Forgotten Adventures: token

## Module Integration
* Advanced Macros (for passing the arguments from Danger Zone into the macro)
* MidiQol (not required, but made writing the macro easier)
* Wall Height (for applying a top and bottom to the walls created, effectively making them have a top of 0 and a bottom randomly set by the zone between -50 and -1.
* Tagger (for adding a zone exclusion to the lasting effect tile, so that the zone isn't retriggered when the token's depth is changed by the macro on failed saves.

## Macro
//this macro executes a dexterity saving throw (DC16) on targeted tokens and, if those fail, applies damage of 1d6 bludgeoning for each 10 feet of elevation they fall (assumes from depth 0). For those that fail, also sets their elevation equal to the bottom of the target area (i.e the pit bottom).

let tokens = args[0].targets, failed = [], updates= [];
const floor = args[0].targetBoundary.bottom;
const depth = Math.abs(floor);
if(!tokens?.length) {return}

let damageRoll = await new Roll(`${Math.floor(depth/10)}d6`).evaluate()

for(let token of tokens){ 
    let save = await token.actor.rollAbilitySave("dex"); 
    if(save.total <= 16) {
        failed.push(token); 
    }
    updates.push({"_id":token.id, "elevation": floor}) ;
}

if(failed.length){ 
    //game.dice3d?.showForRoll(damageRoll);
    await new MidiQOL.DamageOnlyWorkflow(null, null, damageRoll.total, "bludgeoning", failed, damageRoll, {flavor: `Targets fall ${depth} feet into a pit, taking ${damageRoll.result} bludgeoning damage and are prone.`});
}

canvas.scene.updateEmbeddedDocuments("Token",updates);