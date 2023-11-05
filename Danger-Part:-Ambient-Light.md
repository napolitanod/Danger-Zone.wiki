> Adds an ambient light to the targeted area.

## Basic
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/AmbientLightPartBasic3.JPG" width="350">

* **Post Creation Event:** Executes an additional process after the light is created and after the given delay. There are 2 options:
   1. Turn Light Off: turns the newly created light off.
   2. Delete Light: deletes the newly created light from the scene (in other words, it is a temporary lighting effect).
* **Tag:** (requires Tagger module). Adds a tag to the ambient light. Useful if you want to add a danger exclusion tag to the light.
* **Delay Start:** in ms, set a delay between trigger of danger and the creation of the ambient light. 
* **Location Offset:** by default, ambient lights are positioned in the center of the target location. An offset can be used to adjust the placement from center position.
  * **Offset X/Y and Min/Max:** set if the offset will be in pixels or in percent pixel amount from the center location (percent is calculated using grid distance). Use min and max to set variability in the amount offset - if the numbers differ, than the variation will be random between those 2 numbers. If they match, then the amount will be consistent on each trigger. Supports negative numbers.
  * **Mirror:** Add additional variation by setting a mirror, which sometimes can flip the position of the placement in relation to center and offset and can sometimes or always adjust the radius of the light (based on the degrees rotated).
* **Basic Settings:** see Foundry VTT documentation for how the other settings available here impact the light instance.

## Animation
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/AmbientLightPartAnimation2.JPG" width="350">

* **Animation Settings:** see Foundry VTT documentation for how the settings available here impact the light instance.

## Advanced
<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/AmbientLightPartAdvanced2.JPG" width="350">

* **Advanced Settings:** see Foundry VTT documentation for how the settings available here impact the light instance.
