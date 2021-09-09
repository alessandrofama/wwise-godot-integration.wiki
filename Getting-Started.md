## Setting up the integration<a name="setting-up-integration"></a>

### 1.1 Installing the integration package (automatically)

Download the latest integration app from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of this repository:

<img src="https://i.imgur.com/C9nmBzI.png" width="60%">

In the app, select your desired platforms, the `project.godot` file of your project and click on `Install`. The app will download and copy the required files over to your project. The integration app will detect if the Wwise integration is already installed. In this case, you will be able to update or uninstall the integration.

Please close the Godot project before installing the integration. Open the Godot project after the installation and check in the output console if the installation succeded.

### 1.2 Installing the integration package (manually)
Download the ``Integration.zip`` file from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) and extract it to your Godot project. This file contains all the scripts and addons required for the Wwise integration to work. Additionally, download the platform you are using (and want to support) from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) and extract the files to ``your-godot-project/wwise/bin/``. 


Add these Autoload scripts manually as showed in the image below:

![](https://user-images.githubusercontent.com/26153311/124278017-056aa180-db46-11eb-8fa8-21716ffea699.png)

Enable the Wwise Setup plugin and wait for the installation to finish.


### 2. Enabling the Wwise addons in Godot
After opening up the project, check that the Wwise addons are enabled. To do that, click on ```Project->Project Settings``` and switch to the ```Plugins```tab. Make sure that ```Wwise Custom Nodes```, ```Wwise IDs Converter``` and ```Wwise Picker``` are enabled:

<img src="https://i.imgur.com/ot1yrK6.png" width="65%">

### 3. SoundBanks settings in Wwise

In the Wwise authoring app, go to your SoundBanks project settings and select the output paths for your banks:

![wwise-soundbanks-output-paths](https://i.imgur.com/7ucftGp.png)

By default, the integration creates the `GeneratedSoundBanks` folder inside the `wwise` directory of the Godot project. Feel free to export the Banks inside of that directory or choose your custom one. Make sure to click on the `Generate header file` checkbox and select a `Header file path`. This will be useful to convert the Wwise IDs to GDScript in the Godot Editor.
Besides that it is required that the individual platform banks folder are named **Windows**, **Mac**, **Linux**, **Android** and **iOS** as demonstrated in the screenshot above.
Make sure to disable the `Use SoundBank names` setting, otherwise our custom nodes will not work.

If you decide to choose your own custom path, don't forget to change the `Base Path` setting in Wwise's `Common User Settings` located in the project settings:

![](https://i.imgur.com/vKZsbNM.png)

### 4. Converting the Wwise IDs in Godot

The integration ships with a `Convert Wwise IDs` tool that will convert the C++ header file containing the Wwise Ids to GDScript. To use the tool click on `Project->Tools->Convert Wwise IDs` and select the `Wwise_IDs` header file that was exported after generating the SoundBanks. The tool will generate a `wwise_ids` GDScript file you can reference by accessing the `AK` class. 

The integration is now ready to use.