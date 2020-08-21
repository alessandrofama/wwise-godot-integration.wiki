# Tutorials

## Table of Contents

* [Setting up the integration](#setting-up-integration)
* [Loading Banks](#loading-banks)
* [Registering a Listener](#register-listener)
* [Posting your first Event](#posting-first-event)
* [Using the Area and Body Entered/Exited Signals](#area-body-enter)



***




## Setting up the integration<a name="setting-up-integration"></a>

### Installing the integration package

Download the latest integration app from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of this repository:

<img src="https://i.imgur.com/C9nmBzI.png" width="60%">

In the app, select your desired platforms, the `project.godot` file of your project and click on `Install`. The app will download and copy the required files over to your project. The integration app will detect if the Wwise integration is already installed. In this case, you will be able to update or uninstall the integration.

### SoundBanks settings in Wwise

In the Wwise authoring app, go to your SoundBanks project settings and select the output paths for your banks:

![wwise-soundbanks-output-paths](https://i.imgur.com/7ucftGp.png)

By default, the integration creates the `GeneratedSoundBanks` folder inside the `wwise` directory of the Godot project. Feel free to export the Banks inside of that directory or choose your custom one. Make sure to click on the `Generate header file` checkbox and select a `Header file path`. This will be useful to convert the Wwise IDs to GDScript in the Godot Editor.

If you decide to choose your own custom path, don't forget to change the `Base Path` setting in Wwise's `Common User Settings` located in the project settings:

![](https://i.imgur.com/vKZsbNM.png)


### Converting the Wwise IDs in Godot

The integration ships with a `Convert Wwise IDs` tool that will convert the C++ header file containing the Wwise Ids to GDScript. To use the tool click on `Project->Tools->Convert Wwise IDs` and select the `Wwise_IDs` header file that was exported after generating the SoundBanks. The tool will generate a `wwise_ids` GDScript file you can reference by accessing the `AK` class.

## Loading Banks<a name="loading-banks"></a>

### Loading Banks by using the AkBank node
Create a new node and select the `AkBank` node from the node list:

![](https://i.imgur.com/1Xpaws3.png)

In the inspector, select your desired bank and specify when the bank should be loaded or unloaded in `Load On` and `Unload on`: 

![](https://i.imgur.com/qsljJls.png)

Make sure to load the automatically exported `Init` bank before other banks in your project. 

### Loading Banks with GDScript

To load a bank with GDScript call [[ load_bank | Wwise-GDNative-interface#load-bank ]] or [[ load_bank_id | Wwise-GDNative-interface#load-bank-id ]]. 

Note: The first string version will only work if you checked the `Use SoundBank names` in the SoundBanks project settings in the authoring app.

Example:

```
var result = Wwise.load_bank_id(AK.BANKS.INIT)
print(result)
```

## Registering a Listener<a name="register-listener"></a>
### Registering a Listener using the AkListener node
To register a listener, create a new node and select the `AkListener` from the node list:

![](https://i.imgur.com/rgKVzHz.png)

That's it! The listener's position will be updated according to the node's position in the scene.

### Registering a Listener with GDScript

To register a listener in code call [[ register_listener | Wwise-GDNative-interface#register-listener ]]. Make sure to update the listener position by calling [[ set_3d_position | Wwise-GDNative-interface#set-3d-position ]].

Example:

```
Wwise.register_listener(self)
Wwise.set_3d_position(self, self.get_global_transform())
```

***

## Posting your first Event<a name="posting-first-event"></a>
After loading the banks and registering a listener, is it time to play some sounds!

### Posting an Event by using the AkEvent node

Create a new node and select the `AkEvent` node from the node list:

![](https://i.imgur.com/IikYs2N.png)

In the inspector of the AkEvent node you will find various fields:

![](https://i.imgur.com/EmGBImg.png)

If you have converted the Wwise IDs with the provided tool, you will be able to select your desired event from the `Event` drop down list. Select when the event should be posted in `Trigger On`. 

### Posting an Event with GDScript
To post an Event in code first register a GameObject by calling [[ register_game_obj | Wwise-GDNative-interface#register-game-obj ]] and then call [[ post_event | Wwise-GDNative-interface#post-event ]] or [[ post_event_id | Wwise-GDNative-interface#post-event-id ]] on the registered GameObject.

Example:

```
Wwise.register_game_obj(self, self.get_name())
Wwise.post_event_id(AK.EVENTS.MUSIC, self)
```

***

## Using the Area and Body Entered/Exited Signals<a name="area-body-enter"></a>

Often we don't want to post an Event or to set a Switch as soon as the game starts. The integration makes use of the `area_entered`, `area_exited`, `body_entered` and `body_exited` signals to trigger an action on the custom Wwise nodes. 

Let's have a look at this example scene:

![](https://i.imgur.com/xqw3IO5.png) ![](https://i.imgur.com/jC05bXM.png)

We would like to post the Event as soon as it enters the Area on the right. At the same time we can stop the Event when it leaves the area. To achieve this behaviour we select `Area Enter` and `Area Exit` in the `Trigger On` and `Stop On` fields of the AkEvent node:

![](https://i.imgur.com/t3bkMBx.png)

After that, select the Area on the right in the scene tree, switch to the signals tab and connect the `area_entered` signal to the AkEvent node:

![](https://i.imgur.com/TpNtRgQ.png)

Make sure to rename the receiver method to `on_area_entered`, since by default Godot inserts the node's name into the method's name. Repeat this step for the `area_exited` signal. Now by moving the AkEvent with the Area on the left side to the Area on the right side will trigger the Event, while moving the AkEvent back will stop the Event.

![](https://i.imgur.com/xNSLo33.gif)

Note: every Area entering the Area on the right will trigger the Event. To properly filter out which exact Area node should post the Event, add a group tag to the AkEvent node:

![](https://i.imgur.com/qh9U89H.png)

and add the Area that is owned by the AkEvent node to a group with the same name. 

*** 

