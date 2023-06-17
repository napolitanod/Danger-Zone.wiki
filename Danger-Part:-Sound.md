> Adds an ambient sound to the scene at the target location.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/soundPart2.JPG" height="300">

* **Random from Playlist**: toggle playlist input
* **Audio Source:** the location in your data where the audio file is located.
* **Playlist Name:** if 'Random from Playlist' is enabled, this field captures the world's playlist name. When the ambient sound is created, the file will be generated randomly added from the playlist to be the sound's audio file.
* See Foundry documentation for how these settings effect the ambient sound:
  * **Maximum Volume** 
  * **Effect Radius**
  * **Volume Easing**
  * **Constrained by Walls**
* **Location Offset:** by default, the center of an ambient sound is positioned in the center of the target location. An offset can be used to adjust the placement from the center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Mirrors the sound's location if the sound is offset.
* **Delay Start:** delays the creation of the ambient sound for the given amount of milliseconds after the zone triggers.