Events are networked cross-entity communication, and are used with the `entity.sendEvent` function.

> ### entity.sendEvent( functionName, ... )
> _Call a function on any entity component that has it. Useful to call a function on multiple scripts, but incurs the overhead of checking every script component for that function._

If only one or two scripts need the function called, consider calling them directly via a script reference.


***
**event_send**
```javascript
var properties =[	
    {name: 'listener', type: 'gameEntityRef', value:null},
    {name: 'eventName', type: 'string', value:'signal'},

    // readonly
    {name: 'signal', type: 'number', value: 0, min:0, max:1}, 
]; 

function start() {
    
    // Gets the first component of this type.
    this.buttonSFX = this.getParentEntity().getComponentByType('soundEffect');
    
    this.notifySignalChange = function(signal) {
        
        
        // RJNA if no game entity was selected as a listener in the script properties UI
        // this proerty will be null, so just do nothing.
        if (!this.properties.listener) {
            return;
        }
        
        // This is really just so we can see the value of the signal in the UI for easy debugging.
        this.properties.signal = signal;
        // Call the 'event' method on any scripts attached to the listener entity.
        this.properties.listener.sendEvent(this.properties.eventName, signal);
    };
}

function tick(deltaTime, unused1, unused2, unused3, gameControls) {
}

function onTriggerEnter(otherEntity) {
    // check that otherEntity is the local player entity
    // if it is not, we exit early
    if (! otherEntity.properties.tags.has('player')) {
        return;
    }
    
    this.notifySignalChange(1);
    
    if (this.buttonSFX) {
        this.buttonSFX.play();
    }
}

function onTriggerExit(otherEntity) {
    // check that otherEntity is the local player entity
    // if it is not, we exit early
    if (! otherEntity.properties.tags.has('player')) {
        return;
    }
    
    this.notifySignalChange(0);
}

function onTriggerStay(otherEntity ) { 
}

function postCollisionTick(deltaTime, unused1, unused2, unused3, gameControls) {  
}
```


***
**event_receive**
```javascript
var properties =[	
	{name: 'signal', type: 'number', value: 0.0, min:0, max:1},
	{name: 'template', type: 'templateRef', value:null, description:"bla"},
]; 

function start() {    
    
    this._entity = this.getParentEntity();
    
    this.signal = function(signal) {
        if (signal !== 1.0) {
            return;
        }
        
        if (this.properties.template) {
            this.properties.signal = signal;
            var spawnNetworked = true;
            var spawnedEntity = this.spawnEntityFromTemplate(this.properties.template, spawnNetworked, this._entity.transform.properties);
        }
    }.bind(this);
}
```