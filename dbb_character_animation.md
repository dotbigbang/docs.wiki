### Script Author: **meheleventyone**

`dbb_character_animation` acts as a skeletal animation manager for other scripts.
Some scripts that use it are:  `dbb_character_movement` or `br_CharacterMovement` or `AnimationTriggerZone_engine_v5`

**Tip for using it: Don't call methods on it in start, because it may not be initialized yet**

* - add(name, skeletalAnimationRef, actionProperties, onFinished)
   *   Add an animation for playback.
   *   actionProperties: controls looping, etc.
   *   onFinished: (optional) a callback function for when the animation completes.
  ```javascript
  anim.add("running", this.properties.running, {});
  anim.add("jumping", this.properties.jumping, {loop: THREE.LoopOnce, clampWhenFinished: true});
  Anim.add("throw", this.properties.throw, {loop: THREE.LoopOnce, clampWhenFinished: true}, function(){ /* ... */ });
  ```

* `remove(name)`
* `play(name)`
* `adjust(name, actionProperties)`
   * Modify playback properties for a specific animation (example: time scale)
```javascript   
var timeScale = movementSpeed / (runAnimGaitSpeed * uniformScale);
animation.adjust("running", {timeScale: timeScale});
```

* `currentAnimation()`
   * Returns the name of the current animation
* `progress()`
   * Returns how far along the animation is from start to finish [0,1]