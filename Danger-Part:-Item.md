> Adds, removes or updates an item on the target tokens.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/itemPart2.JPG" height="450">

* **Item Names:** list the names of the items that this danger part involves. 
* **Item Compendium:** for cases where an item is being added, if you wish to not have the item in the world, specify here the compendium within which the item can be found.
* **Create as Item Pile:** rather than add the item to the target tokens, this adds the items to the canvas. **Requires Item Piles module**.
* **Update Type:** 
  * **Add items to token** will add the list of items to the targets.
  * **Add items to token unless it already exists** will add items to the targets that are within the listed items and that the token already does not have associated to them.
  * **Delete one instance of each item from token** deletes one instance of each item from the targets. If target has more than one instance, those will remain. Note that quantity is not checked. If you want to reduce quantity, that must be an item update.
  * **Delete all instances of items from token** deletes all items on the list from the targets.
  * **Update items on token** updates the items on each target using the 'Updates' data.
* **Updates** a list of updates that you wish to do to the item that is on the target. This can be existing items or those added by this part. The format is "Item Name": {update object}, where Item Name is replaced by the name of the item from your above list. If more than one item is involved, separate each item update with a comma.
* **Source:** the source actor is optionally defined on each zone and typically represents a boss monster, monster within the lair, or some other actor that is the main protagonist of the danger zone.
  1. **No special treatment:** item changes only effect the targeted tokens.
  2. **Do not apply to source (if targeted):** prevents the item changes from being made to the triggering zone's source actor.
  3. **Apply also to source:** item changes are made to the targeted tokens and also to the zone's source actor, even if it isn't targeted.
  4. **Apply to source instead of targets:** item changes only effect the zone's source actor and targets are ignored.
* **Delay Start:** delays the danger part from generating for the given amount of milliseconds after the zone triggers.
* **Item Tag:** if Tagger module is installed, this line will display, providing the ability to tag the newly created or updated items.