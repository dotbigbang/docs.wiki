## Transform (“transform”)
Every entity has one of these.
It can be accessed via script as entityRef.transform.
A transform’s properties can be edited in the entity inspector, and can be modified by scripts.
Transform components can be in a hierarchy.
This is only allowed for transforms with uniform scale (x equals y equals z).
> _Caveats_
> * Copy/Pasting entities with parented transforms is currently not supported.
> * Importing games with parented transforms is currently not supported.
***
## Camera (“camera”)
Makes the entity able to function as a camera in the scene.
Any new game you create will have one camera entity by default.
***
## Collision (“collision”)
An Entity requires one of these in order to detect and respond to collisions.
For a detailed breakdown of the collision system, see this page.
* layer: Colliders only interact with others on the same “layer”.
* remoteLayer: in a multiplayer game, this property determines how the collider interacts with players who don’t own (that is, didn’t create, and aren’t serving) the entity.
* collider: this is an enum for the shape of the collision volume.
   * You generally want Box, Sphere, or Mesh.
   * After setting this property, you can click the “Collision” button in the editor to automatically set the offset and extents for the collision volume.
* isTrigger: trigger colliders are non-solid and enable the onTrigger* script callbacks.
* isMovable: determines if collision resolution can result in the entity being pushed out of collisions.
> Caveats
> Adding multiple collision components to an entity is possible, but currently it can be tricky to edit multiple colliders on a single entity.
***
## ObjectRenderer (“objectRenderer”)
Attaches a renderable Voxel Object to the entity.
* transparent: controls whether objects can be seen through the model.
* Needed when lowering the renderer’s opacity, otherwise the model will cut a hole out of the scene behind it.
* visibleInDepthPass: controls whether depth-of-field and other shading effects are applied to the model.
* voxelObject: the actual voxelObjectRef to draw.
> Caveats
> Adding multiple objectRenderer components to an entity is not recommended.
***
## ParticleSystem (“particleSystem”)
Adds a particle system to the entity.
You can add multiple to a single entity.
***
## Script (“script”)
Attaches a script instance to the entity. You can add multiple scripts to one entity, but probably don’t add ~30.
* enabled: you can toggle the script off and on.
   * Note that a disabled script cannot be toggled on while the game is running, by another script.
* scriptResource: the scriptRef to instance on the entity.
> Caveats
> * Scripts cannot be reordered on an entity in the editor.
> * The execution order of scripts is not fixed or guaranteed in any way, so be careful to not rely on the execution order in your scripts!
> * Example: many scripts add functionality to themselves in start(), and prior to their start being run will not have that functionality. So, if you accidentally try to call any of those functions in the start of another script, they may or may not exist!
***
## SoundcloudAudio (“soundcloudAudio”)
You can use this component type to stream a track from Soundcloud in your game. 
* trackID: paste the URL for the track.
   * Example: https://soundcloud.com/randomberg/adventure_v2 
**Advice**
* If your track is not playing, try stop/starting your game.
* If your track still is not playing, double check the trackID.
> Caveats
> All normal copyright and broadcasting law applies, so be sensible.
***
## SoundEffect (“soundEffect”)
This attaches a sound effect asset to the entity.
You can add several sound effects to a single entity.
* soundClip: the soundAssetRef to load.
* loopStart, loopEnd: these are timestamps, in seconds. When loop is true, the sound will play up to loopEnd and then return to loopStart to continue playback.
> Caveats
> * Currently, sounds are not previewed when selecting them.
> * Currently, new sounds can only be added by our devs.
> * Playing a sound requires a script.
***
## SkeletalObjectRenderer (“skeletalObjectRenderer”)
Attaches a skeletal object, a bone rig with voxel objects attached to the bones, to the entity.
Skeletal objects have their own, separate editor.
Each user has a personal skeletal object, their avatar.
* skinning: whether or not to use a skinned mesh for the object.
   * Skinned meshes consume fewer resources.
***
## TextRenderer (“textRenderer”)
Displays some text in world space.
* fontFace: the fontAssetRef to use for the text. This is required!
* width: the width of the text box, in world units.
* letterSpacing: extra spacing to apply between letters.
* trackCamera: whether or not the text box should face the active camera.