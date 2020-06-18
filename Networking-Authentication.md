During a game, entities with the ‘net’ tag attached to them will update their Transform and skeletal animations on peers when they change.
**No other data is synced automatically between peers.**
Only entities with the ‘net’ tag are allowed to use `gScriptAPI.net.sendMessage()`.
Other entities’ scripts can make the function call, but it is ignored.
Two functions, `gScriptAPI.net.sendMessage()` and `script.onMessage()`, are used for most net code you will write.

### Example: Syncing A Property (Peer to Peer)
Let’s say our script has a property which may be changed locally on any peer, and the change needs to propagate to the other peers. This assumes the parent entity has the ‘net’ tag.
```javascript
function change_property( new_value ) {
gScriptAPI.net.sendMessage( 
this.getParentEntity(), 'the_property_changed', {changed_to: new_value});
	this.properties.the_property = new_value;
}

function start() {
	this.change_property = change_property.bind( this );
}

function onMessage( type, data ) {
	if (type === 'the_property_changed') {
		this.properties.the_property = data.changed_to;
	}
}
```

### Example: Syncing A Property (Server-Authoritative)
More commonly, you will have a change allowed only on the owner. The owner of an entity is either the server peer, for entities in the game from the start, or the peer who spawned the entity in other cases. So, for example, a peer always owns their own player entity. So here’s the same example, with checks for ownership:
```javascript
function change_property( new_value ) {
    if (gScriptAPI.net.owner(this.entity)) {
        this.properties.the_property = new_value;
        gScriptAPI.net.sendMessage(this.entity, 'on_change', {new_value: new_value});
    } else {
        gScriptAPI.net.sendMessage(this.entity, 'request_change', {new_value: new_value});
    }
}

function start() {
    this.entity = this.getParentEntity();
    this.change_property = change_property.bind(this);
}

function onMessage( type, data ) {
    switch (type) {
        case 'request_change': {
            if (gScriptAPI.net.owner(this.entity)) {
                this.change_property( data.new_value );
            }
        } break;
        case 'on_change': {
            this.properties.the_property = data.new_value;
        } break;
    }
}
```