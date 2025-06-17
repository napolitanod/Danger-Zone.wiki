## Zone Trigger
Each zone has a danger associated with it. The danger defines the size of the target area and the effects. The zone defines if, when and where a danger is triggered. This page talks about the if and the when portion of the zone trigger.

### Determine If and When a Zone Triggers
There are six factors that determine if and when a zone is triggered.

#### 1. Is scene activated?
Only zones on an activated scene may be triggered. 

#### 2. Did the event occur? 
Each zone has a trigger defined.

* Manual: a manual event is met when you manually click the zone's trigger button in the top navigation of the scene.
* Aura: an aura event occurs when a token moves in the zone. With aura events, the moving token is targeted. if 'Target All Tokens in Targeted Area' then all other tokens in the area are also targeted.
* Movement: an movement event occurs when a token moves in the zone. Unlike auras, the targeting is then done randomly across the entire zone as opposed to specifically targeting the moving token.
* Combat Start: event occurs when combat is initiated on the scene.
* Combat End: event occurs when combat is ended on the scene.
* Initiative Count (Ties Lose): event occurs when the combat passes this count in the initiative (as defined using the Count input beside the trigger dropdown in the zone form). This trigger will execute before any combatant with initiative less than the defined count on the zone and after any combatant with an initiative greater than or equal to that (decimals in combatant initiative are ignored).
* Initiative Count (Ties Win): event occurs when the combat reaches this count in the initiative (as defined using the Count input beside the trigger dropdown in the zone form). This event will execute before any combatant with initiative less than or equal to the defined count on the zone and after any combatant with an initiative greater than that (decimals in combatant initiative are ignored).
* Round Start: event occurs with the start of each round, defined by entering a round that has a number greater than the previous round.
* Round End: similar to round start, but does not occur on round 1 end will occur before any round start events when the round changes.
* Turn Start: event occurs with the start of each turn, defined by entering a turn that has a turn or round number greater than the previous turn or round number.
* Turn End: similar to turn start, but does not occur on the first turn of combat and occurs before turn start event when a turn changes.

#### 3. Was the zone selected (for randomized zones)?
Some zones can be configured to trigger randomly. Such zones go through the following process, otherwise for non-randomized zones this condition is automatically met.
     * all active zones that share the same event are grouped - this occurs before likelihood is assessed.
     * one zone is selected at random from this group and becomes the selected zone to trigger. Candidates that carry a greater weight have that proportion higher likelihood of being selected.

#### 4. Was the zone likelihood met? 
Each zone has a given likelihood. This is the percent chance that the zone will actually trigger if the other conditions are met. If this percent chance is met then this condition is met.

#### 5. Is zone enabled?
Only active zones can be triggered.

#### 6. Is combatant in zone?
If zone is triggered by a combat event and the zone has the 'Combatant is in zone' setting enabled then the current combatant must be in the zone else it will not trigger.

Assuming all 5 conditions are met, the zone will be triggered. Zones are triggered one at a time in workflow fashion following a trigger condition.
