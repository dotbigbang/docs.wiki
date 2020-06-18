Script by user @duncan#5637 from Discord.
```javascript
var properties = [
	{name: 'emitterTag', type: 'string', value: '', description: "Tag for emitter objects"}	
];

const STATE_CHANGE = 'state_change';
const REQUEST_UPDATE = 'request_update';
const UPDATE_PEERS = 'update_peers';

function start() {
    this.entity = this.getParentEntity();
    if (!this.entity.properties.tags.has('net')) {
        console.error('net tag missing!');
    }

    this.objectRenderer = this.entity.getComponentByType('objectRenderer');

    var emitterTag = this.properties.emitterTag;
    var emitters =  this.getParentGame().getEntitiesByTag(emitterTag);
    this.emitterStates = new Map(emitters.map((emitter) => [emitter.properties.guid, false]));
    
    this.signal = function(o) {
        var emitter = o.emitter;
        var state = !!o.state;  // truthy/falsy conversion to bool
        if (emitter && this.emitterStates.has(emitter)) {
            this.emitterStates.set(emitter, state);
            this.updateAnimationState();
            gScriptAPI.net.sendMessage(this.entity, STATE_CHANGE, o);
        }
    }.bind(this);

    this.checkEmitterStates = function() {
        return Array.from(this.emitterStates.values()).reduce(
            (x, state) => { return x && state; }, true
        );  // true if all emitter states are true
    }.bind(this);

    this.updateAnimationState = function() {
        if (this.objectRenderer) {
            var allEmittersOn = this.checkEmitterStates();
            var voxelObjectPlayer = this.objectRenderer._voxelObjectPlayer;

            if (allEmittersOn && !voxelObjectPlayer._animating) {
                voxelObjectPlayer.playAnim();
            } else if (!allEmittersOn && voxelObjectPlayer._animating) {
                voxelObjectPlayer.stopAnim();
                voxelObjectPlayer.setAnimFrame(0);
            }
        }
    }.bind(this);

    this.sendEmitterStatesToPeers = function() {
        var o = Object.fromEntries(this.emitterStates.entries());
        gScriptAPI.net.sendMessage(this.entity, UPDATE_PEERS, o);
    }.bind(this);

    // propagation of the emitter state map for late-joiners.
    // necessary due to the initialization race condition between the
    // emitters and receiver and because the Map can't be added to 
    // the receiver's properties as the number of emitters is dynamic 
    gScriptAPI.net.sendMessage(this.entity, REQUEST_UPDATE, {});
}

function onMessage(type, data) {
    switch(type) {
        case STATE_CHANGE: {
            this.emitterStates.set(data.emitter, data.state);
            this.updateAnimationState();
        }; break;
        case REQUEST_UPDATE: {
            if (gScriptAPI.net.owner(this.entity)) {
                this.sendEmitterStatesToPeers();
            }
        }; break;
        case UPDATE_PEERS: {
            for (var [emitter, state] of Object.entries(data)) {
                this.emitterStates.set(emitter, state);
            }
        }; break;
    }
}
```