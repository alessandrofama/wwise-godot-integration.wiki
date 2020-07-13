wip

# 3D Nodes


## AkBank
![ak_bank](https://i.imgur.com/F6yTsVl.png)

### Description
The AkBank node loads or unloads the given `Bank` at the **Game Event** defined in `Load On` and `Unload On`. 

***

## AkEvent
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


## AkListener
![ak_listener](https://i.imgur.com/2jID7LN.png)

### Description
The AkListener node registers the default Listener and updates its position in the game. If `Is Spatial` is active, the node will also register the Listener as a spatial listener. The Listener will be added to `AkRoom` nodes.    

***
 
## AkSwitch
![ak_switch](https://i.imgur.com/Qg6pP5n.png)


### Description
The AkSwitch node sets the given `switch_value` (String) belonging to the given `switch_group` (String) on the GameObject registered with an `AkEvent` node. The Switch will be set based on the selected `Trigger On` event. 

***

## AkState
![ak_state](https://i.imgur.com/2sXqSmR.png)


### Description
The AkState node sets the given `state_value` (String) belonging to the given `state_group` (String). The State will be set based on the selected `Trigger On` event. 

***

# Spatial Audio Nodes