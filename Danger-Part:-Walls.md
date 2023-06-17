# Walls Danger Part
> Creates walls around the boundary of the targeted area.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/wallsPart3.JPG" height="600">

* **Walls on [Top, Bottom, Left, Right]:** these settings control which side of the boundary the walls will be created.
* **Randomized Walls Placed:** for each side where a wall is checked to be created, this will randomly create or not create that wall when the zone is triggered.
* **Restrictions, Proximity settings, Wall Direction and is Door?:** see Foundry documentation for how these settings impact wall behavior. Note that the various wall types (e.g. terrain walls, invisible walls, etc) can all be created via various permutations of these settings.
* **Location Offset:** by default, the center of a wall is positioned around the center of the target location. An offset can be used to adjust the placement from the center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Mirrors the wall's location if the wall is offset.
* **Tag:** (requires Tagger module). Tag the walls created so that you can do things such as add your zone exclusion tag to them.