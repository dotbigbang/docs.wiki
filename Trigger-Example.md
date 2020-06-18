```javascript
var properties =[	
	{name: 'templateToSpawn', type: 'templateRef', value:null, description:"The template to spawn when something enters the trigger."},
]; 


function onTriggerEnter(otherEntity, collisionContact) {
    
    if (!this.properties.templateToSpawn) {
        return;
    }
    
    var transform = otherEntity.transform.properties;
    var otherEntityPosition = transform.position;
    var otherEntityRotation = transform.rotation;
    
        
    var notNetworked = false;
    var spawnedEntity = this.spawnEntityFromTemplate(this.properties.templateToSpawn, notNetworked, {position: otherEntityPosition, rotation: otherEntityRotation});
}
```