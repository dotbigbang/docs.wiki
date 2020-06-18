Welcome to the docs wiki!

This is an experiment.

This is a code block:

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

This is a link to [another page](https://github.com/dotbigbang/docs/wiki/another-page)