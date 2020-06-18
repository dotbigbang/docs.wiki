Like many modern, general-purpose game engines, dot big bang uses an entity component architecture. A Game is made up of entities which represent individual 3D objects in the world: some might do gameplay stuff, some might be purely static and cosmetic.

![](https://i.imgur.com/efWrkI9.png)

Entities are made up of one or more components that add behavior/visuals to the entity. Here are the different types of components:

**Placement**
> ### `transform`
> Every entity has a transform component. It places the entity in space and possibly relative to another one

**Graphics**

> ### `objectRenderer`
> Makes the entity display a voxel-object, which can be animated

> ### `particleSystem`
> We have CPU and GPU particle systems.

> ### `textRenderer`
> Renders smooth 3D text.

> ### `skeletalObjectRenderer`
> Makes the entity display a skeletal object capable of playing skeletal animations.

> ### `camera`
> Defines camera parameters, field of view, render distance etc.

**Collision**

> ### `collision`
> Defines how collisions work with this entity. We support collision groups, an entity can have multiple collision components.

**Audio**

> ### `soundEffect`
> Allows the entity to play a sound effect. We support 3D spatialization via an additional user script.

> ### `soundcloudAudio`
> Plays music tracks from SoundCloud given a SoundCloud track URL.

**Logic**

> ### `script`
> This is the important one for someone who wants to write game logic.
It gives life to the entity by executing the code of a Script resource (see below).

***

## Game loop/lifecycle
* Load game and all resources/assets it depends on 
* Connects to session
* Then game loops:
   * Process received network messages
   * Process/update inputs
   * Update gameplay logic by going through all entities
      * scripts.tick()
      * collision
      * scripts.postcollisionTick()
      * ...
   * Send network messages 
   * Rendering happens

***
## Multiplayer Overview
dot big bang has built-in multiplayer networking and uses a peer to peer model. The first peer that joins a game is nominated as the ‘server peer’. This merely means that they own the networked entities saved in the game.

Ownership is the most important concept to understand for networking in dot big bang. The owner of an Entity is the peer responsible for controlling it. Ownership follows these rules:
> * All networked entities saved in a Game will be owned by the first peer that joins the game.
> * All networked entities spawned after the game is started will be owned by the peer that spawned it. They will be removed from the game when that peer leaves.
> * All non networked entities whether saved in the game or spawned are considered to be owned by all peers as they don’t participate in networking.
Networked entities will broadcast changes to their transform and if applicable their skeletal animation automatically from the peer that owns them. All other data needs to be sent via our simple network messaging system:
> * All messages sent from the owner of an entity will be sent to all connected peers.
> * All messages sent from non-owners of an entity will only be sent to the owning peer.

This allows a lot of flexibility in how you organise your game logic across peers. It’s possible to support a traditional client-server architecture as well as allowing parts of the game to be distributed across all the players in the game.

Currently there is no way to manually transfer ownership of an entity. However when the ‘server peer’ leaves a new peer will be nominated as the server and gain ownership of the networked entities saved in the game. Right now there isn’t an equivalent for non-server peers that leave whilst owning networked entities but it’s something we are exploring.

See Writing Netcode for more details and examples.

***
## Resources overview
Unlike a traditional game engine, all resources for games in dot big bang are loaded from the network.

The main resources used in games are:
> * Voxel objects
> * Skeletal objects (e.g. a complete character)
> * Scripts
> * Templates
> * Sound Effects
> * Fonts
Templates allow you to capture the state of an entity (including the state of all its components) and later spawn that entity at runtime. You might have heard this concept referred to as a prefab in other engines. We sometimes use templates to manually place many of the same entity as well.
### [Next: Scripting Overview](https://github.com/dotbigbang/docs/wiki/Scripting-Overview)