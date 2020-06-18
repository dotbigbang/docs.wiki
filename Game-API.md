## Properties
`game.properties.cameraEntity`

## Common API Calls
* `game.getGameRenderer()`
   * Returns the renderer, which you can use to dynamically change things like vignette and bloom.
* `game.getEntitiesByTag( ‘foo’ )`
   * Returns an array of entities with the tag, used very often.
* `game.getEntityByGUID( guid )`
   * Commonly used in net code contexts, where you send the guid in a message and peers can look up the entity locally.
   * Can also be used to see if an entity still exists.
   * This is a table lookup, so don’t worry about doing it often.
* `game.removeEntity( entity )`
* `game.unspawnEntity( entity )`
* `game.spawnEntityFromTemplate( templateRef [, spawnOnPeers? [, prs ]] )`

## Global Script API (gScriptAPI)
Accessed in scripts as gScriptAPI. For documentation, see https://docs.dotbigbang.com 


