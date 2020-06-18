```javascript
var properties =[	
    {name: 'movementSpeed', type: 'number', value: 30, min:0, max:100, description: "How fast the entity should move.", displayName: "Movement Speed"},
]; 


// Start is called when the game starts, before tick()
function start() {
    // Get the parent entity of this script component and assign it to a member variable for convenience.
    this.entity = this.getParentEntity();
}


// Tick is called every game update, deltaTime is the elapsed time since the last frame in seconds.
function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    // Get the transform of our parent entity, this holds the position, rotation and scale of our entity.
    var transform = this.entity.transform;
    
    
    // Get position / rotation / scale from the transform.
    var position = transform.properties.position;

    var movement = new THREE.Vector3(-gameControls.moveRight, 0, gameControls.moveForward);
    movement.multiplyScalar(deltaTime * this.properties.movementSpeed);
    
    position.add(movement);
}
```