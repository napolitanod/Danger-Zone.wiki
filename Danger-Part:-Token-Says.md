# Token Says Danger Part
> Makes targeted tokens say something, either audibly or via chat. **(requires Token Says module)**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/tokenSaysPart.JPG" height="300">

* **Type:** choose audio track or chat bubble/message for saying. Audio tracks play from a playlist while chat messages generate from direct text or randomly from a rollable table.
* **Compendium:** enter the compendium name to source the playlist or rollable table from. If left blank then these are sourced from the world, provided that Token Says settings allow for that.
* **Saying Source:** the name of the playlist or rollable table to pull from. If this is an audio saying then the playlist name is required, else this can be left blank for chat message sayings.
* **Saying:** the name of the track to play or the actual text to chat. If this is left blank then the saying is randomly generated from the provided playlist or rollable table.
* **Likelihood:** the percent chance that the token will actually say this thing when the zone triggers.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** saying  comes from the targeted tokens.
  2. **Do not apply to source (if targeted):** saying will not generate from the triggering zone's source actor.
  3. **Apply also to source:** saying comes from the targeted tokens. It also comes from the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** saying always comes from the zone's source actor and all targets are ignored.
* **Delay Start:** delays the token says from generating for the given amount of milliseconds after the danger triggers.