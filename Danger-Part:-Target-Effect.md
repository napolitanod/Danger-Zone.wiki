> Plays an animated effect within the targeted location beneath any targeted tokens, typically representing an after effect or impact effect that follows the primary or source effect. **Requires Sequencer module**.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/targetEffectPart3.JPG" height="450">

* **Image or Video:** the file path to the .webm, .png or other image that will display for the effect.
* **Randomize Wildcard .webm:** check this box to have the returned image randomized based on the file path provided (the file path must make use of at least one wildcard operator). Allows for varying the image displayed for the effect.
* **Scale:** by default the effect will be scaled according to the scale of the selected file. This allows for it to be scaled larger or smaller.
* **Random Rotation:** Adds a random rotation to the effect so that it doesn't look the same each time it plays.
* **Number of Repeats:** the number of times to play the effect (effect will always play once).
* **Duration:** the maximum amount of time that effect will play in milliseconds. If set to 0 then the effect will play until completion.
* **Audio:** the audio is timed to coincide with the target visual effect. 
  * **Random from Playlist**: toggle playlist input
  * **Audio Source:** the location in your data where the audio file is located.
  * **Playlist Name:** if 'Random from Playlist' is enabled, this field captures the world's playlist name. When audio is played the sound will be generated randomly from the playlist.
  * **Sound Volume:** set the volume that the sound will play at.
* **Display Below Token:** shows the image beneath any tokens in the location.
* **Location Offset:** by default, the center of an effect is positioned in the center of the target location. An offset can be used to adjust the placement from the center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Add additional variation by setting a mirror, which sometimes can flip the position of the placement of the effect in relation to center and offset and can sometimes or always mirror the effect.
* **Delay Start:** delays effect generation for the given amount of milliseconds after the zone triggers.