Scripts in dot big bang are currently written in Javascript. Scripts can implement methods that are called by the engine to do various things.

## Tips & Tricks
* Scripts are live-edited, and get recompiled when you stop typing.
* When writing or a loop in a script, be sure the game is paused or stopped! We will fix this for release!

## Engine methods
Each script can optionally implement several callback functions for the engine. When you create a script, stubs for each of these are added to the file automatically. You are free to remove callbacks you don’t need for a particular script.

* `function start()`
   * Called when the parent game first starts, when a script is added to an entity, when a script is edited, after a small delay.
   * This is where you should initialize your script. This generally means doing any needed lookups of other components, entities, etc.
   * For networked scripts, this often means some logic to handle people joining an ongoing game (example: if someone is wearing a hat, and I join, their player entity needs to spawn their hat in my session).
* `function reset()`
   * Called when the parent game is stopped.
   * Some stuff you may do will create state that the engine does not clean up automatically. You can do so explicitly in this callback.
   * Examples: custom THREE.js geometry.
* `function onCollisionEnter(otherEntity, collisionContact)`
   * Called when the parent entity enters a collision with another entity.
   * otherEntity is a reference suitable for anything you may want to do.
   * collisionContact is a THREE.Vector3.
* `function onTriggerEnter(otherEntity)`
   * A Collision component can be marked as a Trigger. This makes it non-solid and enables this function, for both the entity with the Trigger and other entities that enter its Trigger.
   * Example: if entity A has a trigger and entity B enters it, A’s scripts will have this function called and B passed in, and B’s scripts will have this function called and A passed in.
* `function onTriggerStay(otherEntity)`
   * Called for each tick that an entity is in intersection with a Trigger except the onTriggerExit tick, for both that entity and the Trigger entity.
* `function onTriggerExit(otherEntity)`
   * Called when an entity exits a Trigger collider, for both that entity and the Trigger entity.
* `function onCollisionCorrection(correctionVector)`
   * Called during collision detection and resolution.
   * correctionVector is a  THREE.Vector3. It represents a translation that was applied by the collision system to move the entity out of penetration with other entities during collision resolution.
   * You can use this to detect the angle of a collision, example: how steep of a slope is the player standing on.
* `function postCollisionTick(deltaTime, unused1, unused2, unused3, gameControls)`
   * Called per-frame, after all collision detection and resolution.
   * This is useful for things that need to use the position of an entity after it has been corrected by the collision system e.g. a player camera or a UI marker.	

## Properties

Entities and components each have a collection of properties, and scripts have custom properties specified in their file. Each script file begins with:
```javascript
this.properties = [
/*your properties here*/ 
];
```
And a property is specified like so:
```javascript
	{name: ”foo”, type: “number”, value: 0}
```
Each property has, at minimum, a name, a type, and a default value. Some property types have additional requirements, and all properties have several optional attributes:
> * visible: should the property be visible in the inspector or not?
> * description: a string for documenting the property.
> * displayName: what to call the property in the inspector instead of its actual name.
>    * For example, a property name like “foo_bar” might have a displayName of “Foo Bar”, etc.
When creating a new script, its properties list will be pre-filled with many commented-out example properties, which will help familiarize the different types and options.

