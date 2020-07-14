### **Usage will change slightly both when typescript and library includes are implemented, however I will try to keep things as reverse-compatible as possible**

The Generic_Interface script doesn't have any inherent functionality on it's own, but instead is a tool for other scripts to utilize in order to trigger event based functionality in separate entities. You can think of these events the same way as the `start()`, `tick()`, and other various physics hooks the engine already offers, except your scripts are responsible for deciding when they fire.

To get started, you would add Generic_Interface to the entity that you want to utilize it, and start your custom functionality something like this:

```javascript
var properties =[];

function start() {
    this._ent = this.getParentEntity();
    this.InterfaceScript = this._ent.getScriptByName('Generic_Interface');

    this._isInit = false;
    this.init = () => {
       this._isInit = true;
    }
}

function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    if (!this._isInit){this.init();} 
}
```

This is just a simple starting point, where the `this.init` function is called after all entities `start()` hooks are called, in order to ensure the data structures have already been defined before we start using them. This won't be an issue once Typescript releases and you can just define everything directly in the `start()`. Now that we are ready to start working with the library. Go ahead and fill out your `this.init` function with these lines:

```javascript
this.i_Damage = new this.InterfaceScript.Interface(this, 'damage');
        
this.i_Damage.on('applydamage', (data) => {
    //Do stuff
    //Such as subtracting health, playing animations, etc.
});
```

The first line creates a new `interface` on the owning entity itself, named 'damage'. The next part is hooking the 'applydamage' event to the function passed, whenever another script fires off the 'applydamage' event our code will be executed. You can add as many hooks to a single event as you want, and have as many different events belonging to a single interface as you want with basically no increasing overhead beyond RAM consumption for the code itself.
 _(in this example we use arrow functions in order to maintain the value of `this` without using `.bind()`_

We can now trigger our event from other entities seamlessly, using something like this:
```javascript
this.i_Damage.call(TargetEntity, 'applydamage', {source: this.getParentEntity(), damage: 10});
```

This will call the 'applydamage' event on TargetEntity, passing along our data object containing any information we may need on the other end.



## Interface Class Breakdown
_class_ Interface
* `.on(EventName, Callback)`
> Binds a callback to an event on the interface.
* `.existsOnEnt(Entity)`
> Returns true or false depending on whether or not this interface exists on the target entity.
* `.call(TargetEntity, EventName, Data)`
> Calls the event named `EventName` on the target entity, passing the data parameter on to callbacks.
* `.getAllEntsWithInterface()`
> Returns an array of all entities which implement this interface.
* `.getAllEntsWithInterfaceInRange(range, [ignoreSelf])`
> Returns an array of all entities implementing this interface within a given range of the entity calling it. `ignoreSelf` is true by default.
* `.getAllEntsWithInterfaceInRangeOfPoint(range, point, [ignoreSelf])`
> Returns an array of all entities implementing this interface within a given range of point, which is a vector3. `ignoreSelf` is true by default.
* `.broadcast(EventName, data)`
> Calls an event on every entity which implements this interface.
* `.broadcastInRange(range, EventName, data, [ignoreSelf])`
> Calls an event on every entity which implements this interface, within a given range of the entity making the calls.
* `.broadcastInRangeOfPoint(range, point, EventName, data, ignoreSelf)`
> Calls an event on every entity which implements this interface, within a given range of the target point.

