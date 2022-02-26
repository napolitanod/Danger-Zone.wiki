# Token Says Danger Part
> Makes targeted tokens say something, either audibly or via chat. **(requires Token Says module)**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/tokenSaysPart2.JPG" height="500">

* **Type:** choose audio track or chat bubble/message for saying. Audio tracks play from a playlist while chat messages generate from direct text or randomly from a rollable table.
* **RollTable Compendium:** enter the compendium name to source the rollable table from. If left blank then these are sourced from the world, provided that Token Says settings allow for that.
* **Rollable Table:** the name of the rollable table to pull from. 
* **Chat Message:** the text to chat. If this is left blank then the saying is randomly generated from the provided rollable table.
* **Audio Compendium:** enter the compendium name to source the playlist from. If left blank then these are sourced from the world, provided that Token Says settings allow for that.
* **Playlist:** the name of the playlist.
* **Track/File Path:** the name of the track to play from the playlist or the path to an audio track if playlist is not being used. If this is left blank then the saying is randomly generated from the provided playlist.
* **Volume:** set a volume for the audio.
* **Likelihood:** the percent chance that the token will actually say this thing when the zone triggers.
* **Suppress:** optionally suppress the quotes around sayings, the chat message and/or the chat bubble.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** saying  comes from the targeted tokens.
  2. **Do not apply to source (if targeted):** saying will not generate from the triggering zone's source actor.
  3. **Apply also to source:** saying comes from the targeted tokens. It also comes from the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** saying always comes from the zone's source actor and all targets are ignored.
* **Delay Start:** delays the token says from generating for the given amount of milliseconds after the danger triggers.