# Token Effect Danger Part
> Plays an animated effect on each targeted token. **Requires Sequencer module**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/tokenEffectPart.JPG" height="300">

* **Image or Video:** the file path to the .webm, .png or other image that will display for the effect.
* **Randomize Wildcard .webm:** check this box to have the returned image randomized based on the file path provided (the file path must make use of at least one wildcard operator). Allows for varying the image displayed for the token effect.
* **Scale:** by default the effect will be scaled according to the scale of the selected file. This allows for it to be scaled larger or smaller.
* **Duration:** the maximum amount of time that effect will play in milliseconds. If set to 0 then the effect will be made persistent upon the token.
* **Display Beneath Token:** the effect is situated beneath the token.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** token effect is applied to the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents token effect from being added to the triggering zone's source actor.
  3. **Apply also to source:** token effect is applied to the targeted tokens. It is also applied to the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** token effect is applied to the zone's source actor and all targets are ignored.
* **Delay Start:** delays effect generation for the given amount of milliseconds after the danger triggers.
