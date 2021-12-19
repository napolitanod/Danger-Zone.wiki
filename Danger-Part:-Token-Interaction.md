# Token Interaction Danger Part
> Directly interact with tokens to do things like force saving throws or apply damage. May require certain game systems or modules in order to use.

## Saving Throws (requires DnD5e game system)
> Generate a saving throw from targeted tokens and control how this effects other danger parts.
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/tokenInteractionSavingThrow.JPG" height="600">

* **Activate Saving Throw:** enables saving throw for this zone. 
* **Type and DC:** set the saving throw to be made and DC level.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** saving throw is made by the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents saving throw from being made by the triggering zone's source actor.
  3. **Apply also to source:** saving throw is made by the targeted tokens. It is also made by the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** saving throw is made by the zone's source actor and all targets are ignored.
* **Based on Result:** set for the various danger parts how they should behave in relation to the save. Note that the part must still be configured in order for it to generate at all:
  1. Generate on success or fail: means that saving throw has no effect on the danger part behavior.
  2. Generate on success only: those tokens that made the save are the ones affected by this part. If a part is at the scene level (e.g. lasting effect), then this requires at least one success to be made in order for the danger to be generated.
  3. Generate on fail only: those tokens that failed the save are the ones affected by this part.  If a part is at the scene level (e.g. lasting effect), then this requires at least one failure to be made in order for the danger to be generated.



* **Delay Start:** delays the token movement for the given amount of milliseconds after the danger triggers.