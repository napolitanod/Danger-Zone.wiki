## Zones Trigger Zone Types
Each zone has a zone type associated with it. The zone type defines the size of the target area and the effects. The zone defines if, when and where a zone type is triggered. This page talks about the if and the when portion of the zone trigger.

### Determine If Triggers
There are three factors that determine if a zone is triggered.
1. Was the trigger condition met? 
     * Manual: a manual trigger condition is met when you manually click the zone's trigger button in the top navigation of the scene.
     * Combat Start: triggers when combat is initiated on the scene.
     * Combat End: triggers when combat is ended on the scene.
     * Round Start: triggers with the start of each round, defined by entering a round that has a number greater than the previous round.
     * Round End: similar to round start, but does not trigger on round 1 end will trigger before any round start triggers when the round changes.
     * Turn Start: triggers with the start of each turn, defined by entering a turn that has a turn or round number greater than the previous turn or round number.
     * Turn End: similar to turn start, but does not trigger on the first turn of combat and triggers before turn start triggers when a turn changes.