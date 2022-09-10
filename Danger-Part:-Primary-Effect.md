> Plays an animated effect within the targeted location. **Requires Sequencer module**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/PrimaryEffectPart3.JPG" height="450">

* **Image or Video:** the file path to the .webm, .png or other image that will display for the effect.
* **Randomize Wildcard .webm:** check this box to have the returned image randomized based on the file path provided (the file path must make use of at least one wildcard operator). Allows for varying the image displayed for the primary effect.
* **Scale:** by default the effect will be scaled according to the scale of the selected file. This allows for it to be scaled larger or smaller.
* **Number of Repeats:** the number of times to play the effect (effect will always play once).
* **Duration:** the maximum amount of time that effect will play in milliseconds. If set to 0 then the effect will play until completion.
  * note: if you have enabled Source to Target, then duration marks the time difference between effects when multiple sources are on the scene for the same danger. A 0 value will have each one play as soon as the prior one completes. A negative value will move effects closer to simultaneous triggering. This timing is measured in milliseconds.
* **Source to Target:** check this box if the effect is generating from a source. The start point of the effect will come from the zone's source, unless an override source is defined (see below).
* **Source Location:** when source to target is checked, this defines what is meant by 'source'. The source actor and areas are set up on the zone.
* **Reverse Flow: if 'Source to Target' is selected and this is checked, instead of the effect coming from the source to the target, the effect will instead generate from the target and go to the source.
* **Override Source (Tag):** (requires Tagger module). When 'Source to Target' is selected, instead of the effect generating from the zone's source actor, define the source using entities on the scene by giving those entities a tag that matches the tag that you put here. Supports one or more sources.
* **Delay Start:** delays effect generation for the given amount of milliseconds after the zone triggers.
