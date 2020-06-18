## Properties
* `entity.properties.name`
   * This is the name of the entity as shown in the game editor
   * It’s initially set from the name of the voxel or skeletal object used to create the entity.
   * It’s best to look up entities by tag, as names are less reliable, can be duplicated, may have numbers or ‘copy’ appended, etc.
* `entity.properties.guid`
   * This can be used to find an entity in the scene, and is useful when writing net code.
* `entity.properties.tags`
   * tags.has(‘foo’)
   * tags.add(‘bar’)
   * tags.remove(‘baz’)

## Common API Calls
* `entity.sendEvent( functionName, ... )`
   * Call a function on any entity component that has it. Useful to call a function on multiple scripts, but incurs the overhead of checking every script component for that function.
   * If only one or two scripts need the function called, consider calling them directly:
      * `var script = entity.getScriptByName(...);`
      * `if (script) script.functionName(...);`
* `entity.getScriptByName( scriptName )`
   * Will return the first script of name scriptName on the entity.
* `entity.getScriptComponentByRef( scriptRef )`
   * Ostensibly more stable than getScriptByName because script name changes will not affect it.
   * However, you must add a scriptRef property to the script to hold the appropriate scriptRef and remember to set it on any entity which uses the script, & if the property is ever set incorrectly, you will have to look at the entity to debug the problem rather than the script itself.
* `entity.getComponentsByType( componentType )`
   * Returns an array of components of type componentType.
   * These types are all strings, such as “objectRenderer”. The component type name is shown on the component in the game editor’s entity inspector.
* `entity.getComponentByType( componentType )`
   * Same as above, but only returns the first component found.
* `entity.getParentGame()`
   * Get the parent game object.
* `entity.unspawnEntity(entity)`
   * Remove a spawned entity from the game.
* `entity.removeEntity(entity)`
   * Remove an entity that already existed in the game when it started.

## PRS
A prs object is any object with a position, rotation, or scale. Each of those members is optional. These are used when spawning entities. Example:
```javascript
	var prs = { position: foo };
	this.spawnEntityFromTemplate( this.properties.someTemplate, true, prs );
```

## 