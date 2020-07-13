# Tutorials

## Table of Contents

1. [Setting up the integration](#setting-up-integration)



***




## Setting up the integration<a name="setting-up-integration"></a>

### Installing the integration package

Download the latest integration app from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of this repository:

![wwise-godot-integration-app](https://i.imgur.com/DQpOvWy.png)

In the app, select the `project.godot` file of your desired project and click on `Install`. The app will download and copy the required files over to your project. The integration app will detect if the Wwise integration is already installed. In this case, you will be able to update or uninstall the integration.

### SoundBanks settings in Wwise

In the Wwise authoring app, go to your SoundBanks project settings and select the output paths for your banks:

![wwise-soundbanks-output-paths](https://i.imgur.com/7ucftGp.png)

By default, the integration creates the `GeneratedSoundBanks` folder inside the `wwise` directory of the Godot project. Feel free to export the Banks inside of that directory or choose your custom one.

Make sure to click on the `Generate header file` checkbox and select a `Header file path`. This will be useful to convert the Wwise IDs to GDScript in the Godot Editor.

### Converting the Wwise IDs in Godot

The integration ships with a `Convert Wwise IDs` tool that will convert the C++ header file containing the Wwise Ids to GDScript. To use the tool click on `Project->Tools->Convert Wwise IDs` and select the `Wwise_IDs` header file that was exported after generating the SoundBanks. The tool will generate a `wwise_ids` GDScript file you can reference by accessing the `AK` class.

## Loading Banks

### Loading Banks by using the AkBank node
Create a new node and select the `AkBank` node from the node list:

![](https://i.imgur.com/1Xpaws3.png)

In the inspector, select your desired bank and specify when the bank should be loaded or unloaded in `Load On` and `Unload on`: 

![](https://i.imgur.com/qsljJls.png)

Make sure to load the automatically exported `Init` bank before other banks in your project. 

### Loading Banks with GDScript

To load a bank with GDScript call [https://github.com/alessandrofama/wwise-godot-integration/wiki/Wwise-GDNative-interface#load-bank](load_bank()) or [https://github.com/alessandrofama/wwise-godot-integration/wiki/Wwise-GDNative-interface#load-bank-id](load_bank_id()). 

Note: The first string version will only work if you checked the `Use SoundBank names` in the SoundBanks project settings in the authoring app.

Example:

```
var result = Wwise.load_bank_id(AK.BANKS.INIT)
print(result)
```

## Registering a Listener

## Posting your first Event
