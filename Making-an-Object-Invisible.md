

```javascript
var properties =[	
]; 

function start() {
	var entity = this.getParentEntity();
	var objRenderer = entity.getComponentByType("objectRenderer");
	objRenderer._voxelObjectPlayer._object3D.visible = false;
}

function tick() {
	var entity = this.getParentEntity();
	var objRenderer = entity.getComponentByType("objectRenderer");
	objRenderer._voxelObjectPlayer._object3D.visible = false;
}

function reset() {
	var entity = this.getParentEntity();
	var objRenderer = entity.getComponentByType("objectRenderer");
	objRenderer._voxelObjectPlayer._object3D.visible = true;
}
```