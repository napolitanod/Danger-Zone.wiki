> Adds an active effect to the targeted token.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/activeEffectPart3.JPG" height="500">

* **Edit Effect:** launches the Foundry VTT active effect form where you can add active effect data.
* **Max 1 Per Token:** effect will not be added to token a second time if it already exists on the token.
* **Macro Repeat:** (requires Dynamic Effects with Active Effects and Times Up modules) set the DAE macro report. If the active effect has an embedded macro then this will execute the macro on each turn of the targeted token.
* **Enable Effects:** enables each of the effects if they are disabled on the token.
* **Disable Effects:** disables each of the effects if they are enabled on the token.
* **Toggle Effects:** toggles between enabled/disabled for each of the effects if they are present on the token.
* **Delete Effects:** deletes each of the effects if they are present on the token.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** active effect changes are made to the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents the active effect changes from being made to the triggering zone's source actor (if it is targeted).
  3. **Apply also to source:** active effect changes are made to the targeted tokens and also the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** active effect changes are made to the zone's source actor and targets are ignored.
* **Delay Start:** delays the addition of the active effect for the given amount of milliseconds after the zone triggers.
