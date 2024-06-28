**Due to Warpgate module being pulled, this danger part is not currently available in Foundry VTT v12

> Alters targeted tokens to do things like change token or token actor data or add/remove/alter items and active effects. **(Requires Warp Gate module)**.
> * Note that this part is in beta and as the form is structured it requires you to understand token data structure. See Warpgate documentation for more info on how mutation data is passed into it (https://github.com/trioderegion/warpgate/wiki)

<img src="https://github.com/napolitanod/Danger-Zone/blob/main/.gitImage/r9/mutatePart.JPG" height="width: 250">

* **Token:** enter object data in key,value pairs (e.g. width: 100, height: 400). This will pass into Warpgate's mutation API as the token update.
* **Actor:** enter object data in key,value pairs (e.g. width: 100, height: 400). This will pass into Warpgate's mutation API as the actor update.
* **Embedded:** enter object data in key,value pairs (e.g. width: 100, height: 400). This will pass into Warpgate's mutation API as the embedded update.

* **Mutation is Permanent**: By default, Warpgate mutations can be reverted so data is temporary on the token. Checking this will make the mutation permanent and it cannot be reverted to a former state.
* **Delay Start:** delays the token spawn for the given amount of milliseconds after the zone triggers.
* **Tag:** (requires the Tagger module). Add a tag to the token that is mutated. Useful in order to do things like set your zone exclusion tag on the token.