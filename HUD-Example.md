This script creates voxel and text UI elements to represent a health bar. The voxel object has eleven frames, with 0 being empty and each consecutive frame filling the bar by 10%. You could make a longer animation to get a higher level of accuracy in your progress bar, up to one frame per one voxel. The voxel element we will use here is this one:
https://earlyaccess.dotbigbang.com/share/object/19a6d6a100114cb79e9d78c1f42a17f0/Legend_UI_HealthBar

For our testing purposes, one 'HP' is removed every two seconds.

```javascript
var properties = [
    //Health bar example voxel object: Legend_UI_HealthBar - https://earlyaccess.dotbigbang.com/voxelobjectviewer/19a6d6a100114cb79e9d78c1f42a17f0/Legend_UI_HealthBar
    {name: 'vox_HealthBar', type: 'voxelObjectRef', value:null, description:"Health Bar Voxel Object"},
	{name: 'someFont', type: 'fontAssetRef', value:null, description:"bla"}
]; 

function start() {
	this._ent = this.getParentEntity();
	this.UpdateHUDElements = _UpdateHUDElements.bind(this);
	this.CreateHUD = _CreateHUD.bind(this);

    if (gScriptAPI.net.owner(this._ent)) {//Make sure we only do this for the owner of this player entity
        this.CurrentHealth = 10;
        this.MaxHealth = 10;
        this.timeCount = 0;
        this.isDead = false;
        this.CreateHUD()
    }
}

function tick(deltaTime, unused1, unused2, unused3, gameControls) {
    if (gScriptAPI.net.owner(this._ent)) {//Make sure we are the owner
        
        // Refresh our HUD elements from data. You wouldn't necesarrily want to do this every frame, hooking to changes
        // in your data instead (such as with an event dispatcher) would be a more performant approach.
        this.UpdateHUDElements();

        this.timeCount += deltaTime;
        if (this.timeCount > 2 && this.isDead == false){//Once two seconds have passed and while we are still alive.
            this.timeCount = 0;//Reset our timer count
            this.CurrentHealth -= 1; //Take one damage
            if (this.CurrentHealth == 0){//Die if we are out of HP
                console.log('You died!');
                this.isDead = true;
            }
        }
	}
}


function _UpdateHUDElements(){
	//Get the current health percentage, and convert that to the correct animation frame.
    let HealthFrame = Math.round( (this.CurrentHealth / this.MaxHealth) * 10 )
    //Set our UI Voxel element to the correct animation frame.
    this.ui_HealthBar.getVoxelObjectPlayer().setAnimFrame(HealthFrame);
    //Update the text element string
	this.ui_HealthText.text = `${this.CurrentHealth} / ${this.MaxHealth}`
}

function _CreateHUD(){
	//Create, position and stop our voxel UI element from animating.
	this.ui_HealthBar = gScriptAPI.ui.createVoxelObject(this.properties.vox_HealthBar);
	this.ui_HealthBar.setPosition(new THREE.Vector2(0.01, 0.99));//Top left of screen
    this.ui_HealthBar.getVoxelObjectPlayer().stopAnim();
    //Create and position our text element, created second so it displays on top of our voxel element.
	this.ui_HealthText = gScriptAPI.ui.createText(this.properties.someFont, "5/5");
	this.ui_HealthText.setPosition(new THREE.Vector2(0.05, 0.94))//On topish of our progress bar
}
```