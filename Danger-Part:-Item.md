> Adds, removes or updates an item on the target tokens.

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/itemPart.JPG" height="450">

* **Item Names:** list the names of the items that this danger part involves. More than one can be listed and they must be precise in spelling, punctuation and case. Separate each name by double pipes ||.
* **Item Compendium:** for cases where an item is being added, if you wish to not have the item in the world, specify here the compendium within which the item can be found.
* **Create as Item Pile:** rather than add the item to the target tokens, this adds the items to the canvas. **Requires Item Piles module**.
* **Update Type:** 
  * **Add items to token** will add the list of items to the targets.
  * **Add items to token unless it already exists** will add items to the targets that are within the listed items and that the token already does not have associated to them.
  * **Delete one instance of each item from token** deletes one instance of each item from the targets. If target has more than one instance, those will remain. Note that quantity is not checked. If you want to reduce quantity, that must be an item update.
  * **Delete all instances of items from token** deletes all items from the targets that are on the list.
  * **Update items on token** updates the items on each target using the 'Updates' data.
* **Updates** a list of updates that you wish to do to the item that is on the target. This can be existing items or those added by this part. The format is "Item Name": {update object}, where Item Name is replaced by the name of the item from your above list. If more than one item is involved, separate each item update with a comma.
* **Delay Start:** delays the danger part from generating for the given amount of milliseconds after the zone triggers.
* **Item Tag:** if Tagger module is installed, this line will display, providing the ability to tag the newly created or updated items.