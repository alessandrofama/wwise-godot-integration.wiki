## Setting up the integration<a name="getting-started-4.0"></a>

In this tutorial, I will guide you through the process of setting up Wwise integration in Godot. By following these three easy steps, you'll be able to get started with Wwise quickly and efficiently.

### Step 1: Installing the Integration Package
To begin, download the integration add-on from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of the repository. 

It's important to note that each release corresponds to a specific version of both the Wwise SDK and the Godot Engine. You can identify the compatibility of a release by checking its filename. For example, the release "Godot 4.0.3 stable" and "Wwise 2022.1" indicates compatibility with those versions:

<br><br>
<img width="676" alt="wwise-godot-integration-package" src="https://github.com/alessandrofama/wwise-godot-integration/assets/26153311/fedc3092-c90e-4225-a1f7-97a18b1ade22">
<br><br>


Once downloaded, extract the package to your Godot project root directory (ensure that Godot is closed during this step). If you encounter any errors, you may need to restart Godot after importing the addon for the first time. Your project folder structure should look like this one after extracting the files to an empty project:

<br><br>
<img width="465" alt="Screenshot 2023-08-30 at 16 59 52" src="https://github.com/alessandrofama/wwise-godot-integration/assets/26153311/193d3b2a-ab86-46a4-9dbb-5c523198faa3">
<br><br>

- Located in the `addons/Wwise` directory are all the pertinent files related to the addon, including the platform-specific native libraries.
- For your generated soundbanks, please utilize the preconfigured `GeneratedSoundBanks` folder. However, it's important to note that you'll still have the flexibility to define a customized path for your banks at your convenience.


After extracting the package, open Godot and navigate to the Plugins tab in the Project Settings. Make sure the Wwise plugin is activated.



### Step 2: Configuring SoundBank Settings in Wwise

Launch the Wwise authoring app and access your SoundBank project settings. Here, you need to define the output paths for your banks.

<br><br>
![wwise-soundbanks-output-paths](https://i.imgur.com/7ucftGp.png)
<br><br>

By default, the integration includes a `GeneratedSoundBanks` folder within the root directory of your Godot project. You can choose to export your banks to this folder or specify a custom location. Additionally, ensure that the individual platform banks folders are named **Windows**, **Mac**, **Linux**, **Android**, and **iOS** as illustrated in the screenshot above.

If you opt for a custom path, remember to update the `Base Path setting` in `Wwise's Common User Settings` found in the advanced project settings in Godot:

<br><br>
![](https://i.imgur.com/vKZsbNM.png)
<br><br>

### Step 3: Generating Wwise IDs in Godot

The integration package provides a tool that generates the necessary Wwise IDs for seamless integration. To use this tool, ensure that the Wwise Authoring application is open. Locate the WAAPI Picker in the bottom dock of Godot and click on the "Generate Wwise IDs" button.

<br><br>
<img width="598" alt="wwise-godot-waapi-picker" src="https://github.com/alessandrofama/wwise-godot-integration/assets/26153311/e5e6d0a8-0a76-48d2-aab2-57001c7eb9e9">
<br><br>

A file dialogue will appear, prompting you to select the existing `wwise_ids.gd` file located in `res://GeneratedSoundBanks`. Overwrite the existing file with the newly generated one. You will be able to access the id's by referencing the AK class in GDScript.

After generating the IDs, restart the Godot Editor. The integration setup will now be complete and ready for use.

By following these three steps, you have successfully set up the Wwise integration in Godot.