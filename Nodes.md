
# Nodes List
### 3D

* [AkBank](#ak-bank)
* [AkEvent](#ak-event)
* [AkListener](#ak-listener)
* [AkSwitch](#ak-switch)
* [AkState](#ak-state)
* [AkEnvironment](#ak-environment)

### 2D
* [AkBank2D](#ak-bank-2d)
* [AkEvent2D](#ak-event-2d)
* [AkListener2D](#ak-listener-2d)
* [AkSwitch2D](#ak-switch-2d)
* [AkState2D](#ak-state-2d)

### Spatial Audio
* [AkGeometry](#ak-geometry)
* [AkRoom](#ak-room)
* [AkEarlyReflections](#ak-early-reflections)

***


## AkBank <a name="ak-bank"></a>
![ak_bank](https://i.imgur.com/F6yTsVl.png)

### Description
The AkBank node loads or unloads the given `Bank` at the **Game Event** defined in `Load On` and `Unload On`. 

***

## AkEvent <a name="ak-event"></a>
![ak_event](https://i.imgur.com/JsCJ3XR.png)

### Description
The AkEvent node posts or stops the given `Event` at the **Game Event** defined in `Trigger On` and `Stop On`. `Stop Fade Time` describes the time in milliseconds that the Event will take to fade out when stopped. You can change the interpolation curve for the fade out in `Stop Interpolation Curve`. If the checkbox `Use Callback` is active, you can select a `Callback Type` and a `Callback Receiver` **NodePath**. The `Callback Receiver` node should hold a script with the corresponding callback receiver method. For the `AK_EndOfEvent` callback the method would look like:

```
func _on_end_of_event(data):
	print(data)
```

You can find the predefined name of the remaining callbacks in the `Signals` class defined in `ak_utils.gd`.
The Event will be affected by the `AkEnvironment` nodes present in the scene if `Is Environment Active` is active. Similarly, the Event will be added to Spatial Audio `AkRoom` nodes if `Is Spatial` is checked.

***


## AkListener <a name="ak-listener"></a>
![ak_listener](https://i.imgur.com/2jID7LN.png)

### Description
The AkListener node registers the default Listener and updates its position in the game. If `Is Spatial` is active, the node will also register the Listener as a spatial listener. The Listener will be added to `AkRoom` nodes.    

***
 
## AkSwitch <a name="ak-switch"></a>
![ak_switch](https://i.imgur.com/Qg6pP5n.png)


### Description
The AkSwitch node sets the given `Switch Value` (String) belonging to the given `Switch Group` (String) on the GameObject registered with an `AkEvent` node. The Switch will be set based on the selected `Trigger On` event. 

***

## AkState <a name="ak-state"></a>
![ak_state](https://i.imgur.com/2sXqSmR.png)


### Description
The AkState node sets the given `State Value` (String) belonging to the given `State Group` (String). The State will be set based on the selected `Trigger On` event. 

***

## AkEnvironment <a name="ak-environment"></a>
![ak_environment](https://i.imgur.com/UeriD31.png)


### Description
The AkEnvironment node defines a reverb zone with the given `Aux Bus`. All `AkEvent` nodes with attached Rigid or Kinematic bodies that have the `Is Environment Aware` bool checked will have the reverb applied when entering the Environment. A Collision Shape needs to be attached to this node to work properly. If an `AkEvent` is inside multiple Environments, the `AkEnvironment` with a lower `Env Priority` will be applied.  

***

## AkBank2D <a name="ak-bank-2d"></a>
<img src="https://i.imgur.com/4FsS8Yn.png" width="35%">

### Description
The AkBank2D node loads or unloads the given `Bank` at the **Game Event** defined in `Load On` and `Unload On`. 

***

## AkEvent2D <a name="ak-event-2d"></a>
<img src="https://i.imgur.com/f4fPD1V.png" width="35%">

### Description
The AkEvent2D node posts or stops the given `Event` at the **Game Event** defined in `Trigger On` and `Stop On`. `Stop Fade Time` describes the time in milliseconds that the Event will take to fade out when stopped. You can change the interpolation curve for the fade out in `Stop Interpolation Curve`. If the checkbox `Use Callback` is active, you can select a `Callback Type` and a `Callback Receiver` **NodePath**. The `Callback Receiver` node should hold a script with the corresponding callback receiver method. For the `AK_EndOfEvent` callback the method would look like:

```
func _on_end_of_event(data):
	print(data)
```

You can find the predefined name of the remaining callbacks in the `Signals` class defined in `ak_utils.gd`.

***


## AkListener2D <a name="ak-listener-2d"></a>
<img src="https://i.imgur.com/0hPqkUA.png" width="35%">

### Description
The AkListener2D node registers the default Listener and updates its position in-game.  

***
 
## AkSwitch2D <a name="ak-switch-2d"></a>
<img src="https://i.imgur.com/Y4zBaZl.png" width="35%">

### Description
The AkSwitch2D node sets the given `Switch Value` (String) belonging to the given `Switch Group` (String) on the GameObject registered with an `AkEvent` node. The Switch will be set based on the selected `Trigger On` event. 

***

## AkState2D <a name="ak-state-2d"></a>
<img src="https://i.imgur.com/Ydn2H6B.png" width="35%">


### Description
The AkState2D node sets the given `State Value` (String) belonging to the given `State Group` (String). The State will be set based on the selected `Trigger On` event. 

***

## AkEnvironment <a name="ak-environment"></a>
![ak_environment](https://i.imgur.com/UeriD31.png)


### Description
The AkEnvironment node defines a reverb zone with the given `Aux Bus`. All `AkEvent` nodes with attached Rigid or Kinematic bodies that have the `Is Environment Aware` bool checked will have the reverb applied when entering the Environment. A Collision Shape needs to be attached to this node to work properly. If an `AkEvent` is inside multiple Environments, the `AkEnvironment` with a lower `Env Priority` will be applied.  

***

# Spatial Audio Nodes

## AkGeometry <a name="ak-geometry"></a>
![ak_geometry](https://i.imgur.com/taY61Cn.png)


### Description
The AkGeometry node adds a set of geometry from the Spatial Audio module for geometric reflection and diffaction processing. The node needs to be a child of a `MeshInstance` node. If `Is Static` is checked, the geometry set will not be updated when moving the Mesh. `Enable Diffraction` enables geometric diffraction, `Enable Diffraction On Boundary Edges` enables geometric diffraction on boundary edges for this geometry. You can add the name of an acoustic texture to `Acoustic Texture`. Currently, this only has a cosmetic effect, i.e. displays the color of the texture for the mesh in the Game Object 3D Viewer in the authoring app. By selecting an `AkRoom` node in the `Room field`, the geometry set will be associated with the selected room.

***

## AkRoom <a name="ak-room"></a>
![ak_room](https://i.imgur.com/FHe2wYI.png)

### Description
The AkRoom node registers a Spatial Audio Room. `AkEvent` nodes entering the room will be added to the room and removed from the room if exiting the room. 


***

## AkEarlyReflections <a name="ak-early-reflections"></a>
![ak_early_reflections](https://i.imgur.com/fNlLoZ2.png)

### Description
The AkEarlyReflections node sets the given early reflections auxiliary bus `aux_bus` for a particular game object with the given early reflections `volume`.