# Move Tokens Danger Part
> Moves targeted tokens horizontally, vertically and/or depth-wise on the scene.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/MoveTokensPart.JPG" height="600">

* **Movement Direction:** select the direction that tokens will be moved or make direction be chosen randomly between the two. Leave blank for no movement.
* **Movement Type:** for depth movement, choose 'relative' in order to move the token the given movement distance relative to that token's current elevation (e.g. an updraft). Choose 'set' to set the token's elevation equal to the movement distance (e.g. falling into a pit). Leave blank for no movement.
* **Movement Distance:** set the distance to move in either grid squares or elevation change. The actual movement will be random between (and including) the stated minimum and maximum distance. A negative amount for depth will move lower in depth.
* **Walls Block Target X/Y Move** if a wall comes between the token and the calculated movement distance and this is checked, then the token will instead be moved up to the blocking wall.
* **Doesn't Trigger Zones:** some zones are triggered by token movement (e.g. aura and movement triggered zones). By checking this, the movement caused by this danger will not trigger any zones.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** movement is applied to the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents movement from being added to the triggering zone's source actor.
  3. **Apply also to source:** movement is applied to the targeted tokens. It is also applied to the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** movement is applied to the zone's source actor and all targets are ignored.
* **Move Source to Targeted Area:** if checked, this setting happens regardless of the other movement settings. If the zone has a source actor and that source is on the scene, the token for that source actor will be moved to the targeted location.
* **Delay Start:** delays the token movement for the given amount of milliseconds after the danger triggers.