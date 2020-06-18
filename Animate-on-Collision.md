Script by user @duncan#5637 from Discord.

```javascript
var properties = [    
    {name: 'inactiveFrame', type: 'number', value: 0, min:0, max:10},
    {name: 'activeFrame', type: 'number', value: 1, min:0, max:10}
]; 

const UPDATE_PEERS = 'update_peers';
const REQUEST_UPDATE = 'request_update';

function start() {
    this.entity = this.getParentEntity();

    var voxelObject = this.entity.getComponentByType('objectRenderer');
    if (voxelObject) {
        this.voxelObjectPlayer = voxelObject._voxelObjectPlayer;
        this.voxelObjectPlayer.stopAnim();
        this.voxelObjectPlayer.setAnimFrame(this.properties.inactiveFrame);
    }

    this.update_animation_frame = function(frame) {
        if (gScriptAPI.net.owner(this.entity)) {
            if (frame != null) {
                this.voxelObjectPlayer.setAnimFrame(frame);
            } else frame = this.voxelObjectPlayer._currentFrame;
            gScriptAPI.net.sendMessage(this.entity, UPDATE_PEERS, {'frame': frame});
        } else {
            gScriptAPI.net.sendMessage(this.entity, REQUEST_UPDATE, {'frame': frame});
        }
    }.bind(this);

    // have late-joiners request an update on initialization
    gScriptAPI.net.sendMessage(this.entity, REQUEST_UPDATE, {});
}

function onCollisionEnter(otherEntity, collisionContact) {
    this.update_animation_frame(this.properties.activeFrame);
}

function onCollisionExit(otherEntity, collisionContact) {
    this.update_animation_frame(this.properties.inactiveFrame);
}

function onMessage(type, data) {
    switch (type) {
        case REQUEST_UPDATE: {
            if (gScriptAPI.net.owner(this.entity)) {
                this.update_animation_frame(data.frame);
            }
        } break;
        case UPDATE_PEERS: {
            this.voxelObjectPlayer.setAnimFrame(data.frame);
        } break;
    }
}
```