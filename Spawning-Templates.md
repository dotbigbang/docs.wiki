Let’s say you have an entity template, like a visual effect, that you want to spawn in a multiplayer game. If you want the entity to spawn on every peer, and you want to spawn it at this entity, you can do this:
```javascript
	var transform = this.getParentEntity().transform;
	var prs = { position: transform.properties.position  };
	this.spawnEntityFromTemplate( this.properties.the_template, true, prs );
```
Note, however, that this is network-heavy. The entity has to be spawned, and then all of its information copied across the network. In a game where many templates are spawned, you may need to instead use sendMessage to tell everyone to spawn the template themselves, locally.

You may also want to do this if you need to do some work on the spawned entity, like setting script properties or parenting it to another entity.


### Non networked example
From the example game found [here](https://earlyaccess.dotbigbang.com/game/354f578203d746bfa8c484fa934a1205/dbb-quickstart).
```javascript
var properties =[	
	{name: 'spacing', type: 'number', value: 10, min:1, max:100},
	{name: 'templateToSpawn', type: 'templateRef', value:null, description:"bla"},
]; 

function start() {
    // @bobby initialize the last dropped position to the starting position of the parent entity.
    this._lastDropPosition = this.getParentEntity().transform.properties.position.clone();
    this.entity = this.getParentEntity();
}

function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    
    var transform = this.entity.transform.properties;
    var entityPosition = transform.position;
    var entityRotation = transform.rotation;
    
    var distanceToLastDropPosition = entityPosition.distanceTo(this._lastDropPosition);
    
    if (distanceToLastDropPosition > this.properties.spacing && !gameControls.attack) {
        
        if (!this.properties.templateToSpawn) {
            return;
        }
        
        var notNetworked = false;
        var spawnedEntity = this.spawnEntityFromTemplate(this.properties.templateToSpawn, notNetworked, {position: entityPosition, rotation: entityRotation});

        var spawnedEntityPos = spawnedEntity.transform.properties.position;
        
        spawnedEntityPos.add(this._lastDropPosition.clone().sub(entityPosition).setLength(this.properties.spacing));
        this._lastDropPosition.copy(entityPosition);
    }
}
```