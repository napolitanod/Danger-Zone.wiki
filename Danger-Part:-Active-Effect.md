# Active Effect Danger Part
> Adds an active effect to the targeted token.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/activeEffectPart.JPG" height="300">

* **Edit Effect:** button launches the Foundry VTT active effect form where you can add active effect data.
* **Max 1 Per Token:** if enabled, if a targeted token already has this danger's active effect on it then the effect will not be added. Otherwise a duplicate effect is added.
* **Macro Repeat:** (requires Dynamic Effects with Active Effects and Times Up modules) set the DAE macro report. If the active effect has an embedded macro then this will execute the macro on each turn of the targeted token.
* **Delay Start:** delays the addition of the active effect for the given amount of milliseconds after the danger triggers.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** active effect is added to the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents the active effect from being added to the triggering zone's source actor.
  3. **Apply also to source:** active effect is added to the targeted tokens. It is also added to the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** active effect is added to the zone's source actor and targets are ignored.
