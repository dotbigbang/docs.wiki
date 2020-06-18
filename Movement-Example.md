```javascript
var properties =[	
    // Properties defined here are exposed in the editor user interface. UI components are automatically generated based on the
    // property definitions. Here, because "rotationsPerSecond" has min and max values, the editor creates a slider for it.
    {name: 'rotationsPerSecond', type: 'number', value: 0.5, min:-3, max:3, description: "How fast the entity should spin.", displayName: "Rotations per second"},
]; 


// Start is called when the game starts, before tick()
function start() {
    
    // Get the parent entity of this script component and assign it to a member variable for convenience.
    this._entity = this.getParentEntity();
    
    this._timer = 0;
    this.sineWaveZeroToOne = function() {
        return Math.sin(this._timer) + 1;
    };
    
    this._oneRotationRadians = (THREE.Math.DEG2RAD * 360);
    
    this._initialXPosition = this._entity.transform.properties.position.x;
}


// Tick is called every game update, deltaTime is the elapsed time since the last frame in seconds.
function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    
    this._timer += deltaTime;
    
    // Get the transform of our parent entity, this holds the position, rotation and scale of our entity.
    var transform = this._entity.transform;
    
    
    // Get position / rotation / scale from the transform.
    var position = transform.properties.position;
    var rotation = transform.properties.rotation;
    var scale = transform.properties.scale;
    
    
    // Rotate around the world Y axis.
    // Get the current value of properties.rotationsPerSecond as defined in "properties" at the top of this file and set in the editor UI.
    // Rotations are in radians, so we need to multiply by one complete rotation (we use a helper to convert from degress to radians).
    // We then multiply by deltaTime to make sure we're rotating the correct amount regardless of frame rate (frame rate independence).
    rotation.y += this.properties.rotationsPerSecond * this._oneRotationRadians * deltaTime;
    
    scale.setScalar(1 + (this.sineWaveZeroToOne()/4));
    
    position.x = this._initialXPosition + this.sineWaveZeroToOne() * 20;
}
```