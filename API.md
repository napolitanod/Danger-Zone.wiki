The following methods are available on the api either on dangerZone or game.modules.get('danger-zone').api 

## triggerZone (zoneName, sceneId, restrictToActive = false)
ASYNC
triggers the given zone on the given scene

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id
* @param {boolean} restrictToActive - optional boolean that can be used to restrict the zone trigger only if the zone is active (otherwise zone will trigger regardless)

## toggleZone (zoneName, sceneId)
ASYNC
toggles the active indicator for the given zone on the scene

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id
   
## enableZone(zoneName, sceneId)
ASYNC
activates the given zone on the scene

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id

## disableZone(zoneName, sceneId) 
ASYNC
deactivates the given zone on the scene
 
* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id

## addHighlightZone(zoneName, sceneId, identifier)
ASYNC
Adds the highlight of the zone to the given scene within the highlight layer

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id
* @param {string} identifier - an identifier that user provides that differentiates this highlight layer from other highlight layers created for this zone

## destroyHighlightZone(zoneName, sceneId, identifier)
Deletes the highlight of the zone from the given scene within the highlight layer

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id
* @param {string} identifier - an identifier that user provided when highlight was created that differentiates this highlight layer from other highlight layers created for this zone
