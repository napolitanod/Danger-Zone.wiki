The following methods are available on the api either on dangerZone or game.modules.get('danger-zone').api 

## triggerZone (zoneName, sceneId, options = {})
ASYNC
triggers the given zone on the given scene

* @param {string} zoneName - the zone's title
* @param {string} sceneId - the scene id
* @param {object} options - optional object with configuration data as follows
  > e.g. {activeOnly: true, location: {x:2090, y:1090 , z:8}
  >
  > activeOnly {boolean} - if set to true, the zone won't trigger if it is not active
  >
  > location {object} {x:,y:,z:} - bypasses zone targeting. Provide x,y pixel and z elevation for danger to target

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
