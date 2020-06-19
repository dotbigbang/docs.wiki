## Keyboard, Mouse and GamePad input - GameControls

This object is passed into tick and postCollisionTick, and provides the current tick’s input state.
* High level:
>     this._keyCodeToKeyActionMapping[ f('up arrow') ] = 'moveForward';
>     this._keyCodeToKeyActionMapping[ f('down arrow') ] = 'moveBackward';
>     this._keyCodeToKeyActionMapping[ f('right arrow') ] = 'moveRight';
>     this._keyCodeToKeyActionMapping[ f('left arrow') ] = 'moveLeft';
>     this._keyCodeToKeyActionMapping[ f('w') ] = 'moveForward';
>     this._keyCodeToKeyActionMapping[ f('s') ] = 'moveBackward';
>     this._keyCodeToKeyActionMapping[ f('d') ] = 'moveRight';
>     this._keyCodeToKeyActionMapping[ f('a') ] = 'moveLeft';
>     this._keyCodeToKeyActionMapping[ f('enter') ] = 'attack';
>     this._keyCodeToKeyActionMapping[ f('spacebar') ] = 'jump';
* Low level:
   * gameControls.raw.keys[some_js_keycode], etc.
> Directional controls are numbers; if a player is pushing left, then gameControls.moveLeft will be 1 and gameControls.moveRight will be -1.
> Visit https://keycode.info to get the JS keycode for any key by pressing it.

**Moving based on input:**
```javascript
function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    var transform = this.entity.transform;
    var position = transform.properties.position;
 
    var movement = new THREE.Vector3(-gameControls.moveRight,
                                     0,
                                     gameControls.moveForward);
    
    position.add(movement);
}
```
**Detecting pressed / released events:**
```javascript
function tick(deltaTime, unused1, unused2, unused3, gameControls) {
	if (gameControls.attack || Boolean(gameControls.raw.mouse.buttons & 1)) { 
           //Do stuff
        }
}
```
```javascript
var state = (gameControls.raw.keys[16] || gameControls.raw.keys[81]);
var pressed = state && !(this._previous_state);
this._previous_state = state;
```