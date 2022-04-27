## Setting up the integration<a name="setting-up-integration"></a>

When installaing the Wwise integration, you can choose between an automatic and manual process (1.1 or 1.2):

### 1.1 Installing the integration package (automatically)

Download the latest integration app from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of this repository:

<img src="https://i.imgur.com/C9nmBzI.png" width="60%">

In the app, select your desired platforms, the `project.godot` file of your project and click on `Install`. The app will download and copy the required files over to your project. The integration app will detect if the Wwise integration is already installed. In this case, you will be able to update or uninstall the integration.

Please close the Godot project before installing the integration.

After opening the Godot project, enable the Wwise plugin in the Plugins tab of the Project Settings:

<img width="50%" alt="image" src="https://user-images.githubusercontent.com/26153311/163015186-b96b5413-58fa-4d65-bc5f-422bef65d534.png">


**Important**: On **Windows** you need to install the Windows 10 SDK and the MSVC C++-x64/x86-Buildtools. You can find them as a package in the Visual Studio Installer. For example the MSVC v142 - VS 2019 C++ Build Tools. Installing these usually resolves any errors.

### 1.2 Installing the integration package (manually)
Download the ``Integration.zip`` file from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) and extract it to your Godot project. This file contains all the scripts and addons required for the Wwise integration to work. Additionally, download the platform you are using (and want to support) from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) and extract the files to ``your-godot-project/addons/wwise/bin/``. 

Enable the Wwise plugin in the Plugins tab of the Project Setting.

### 2. SoundBanks settings in Wwise

In the Wwise authoring app, go to your SoundBanks project settings and select the output paths for your banks:

![wwise-soundbanks-output-paths](https://i.imgur.com/7ucftGp.png)

By default, the integration creates the `GeneratedSoundBanks` folder inside the `wwise` directory of the Godot project. Feel free to export the Banks inside of that directory or choose your custom one.
Besides that it is required that the individual platform banks folder are named **Windows**, **Mac**, **Linux**, **Android** and **iOS** as demonstrated in the screenshot above.

**Make sure to disable the `Use SoundBank names` setting, otherwise our custom nodes will not work.**

If you decide to choose your own custom path, don't forget to change the `Base Path` setting in Wwise's `Common User Settings` located in the project settings:

![](https://i.imgur.com/vKZsbNM.png)

### 3. Generating the Wwise IDs in Godot

The integration shipts with the tool "Convert Wwise IDs", which generates the Wwise IDs into a GDScript file. To use this tool, you must have the Wwise Authoring application open. Click on the Waapi Picker in the bottom dock and then click on the "Generate Wwise IDs" button:

<img width="749" alt="image" src="https://user-images.githubusercontent.com/26153311/165613924-e5c9b268-de28-49dc-ba38-ac39768db384.png">

In the file dialogue, select the existing wwise_ids.gd file located in `res://wwise/GeneratedSoundBanks` and overwrite it. The tool creates a `wwise_ids.gd` GDScript file that you can reference by accessing the `AK` class. 

Restart the Godot Editor and the integration will be ready to use.