## Setting up the integration<a name="getting-started-24-1"></a>

In this tutorial, I will guide you through the process of setting up Wwise integration in Godot. By following these three easy steps, you'll be able to get started with Wwise quickly and efficiently.

### Step 1: Installing the Integration Package
To begin, download the integration .zip package from the [Releases page](https://github.com/alessandrofama/wwise-godot-integration/releases) of the repository:

<br>
<img width="500" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/1e033201-9c8a-47ff-a008-382d646387bb">
<br><br>

It's important to note that each release corresponds to a specific version of both the Wwise SDK and the Godot Engine. You can identify the compatibility of a release by checking its filename. For example, the release "Godot 4.3.0 stable" and "Wwise 2024.1.1" indicates compatibility with those versions. If you are using a double-precision build of the Godot Engine, please download the appropriate archive with the `double-precision` suffix.

Once downloaded, extract the package to your Godot project root directory (ensure that Godot is closed during this step). Your project folder structure might look similar to this one after extracting the files to an empty project:

<br>
<img width="400" alt="Screenshot 2023-08-30 at 16 59 52" src="https://github.com/user-attachments/assets/b830398a-e49b-48e2-b387-ec75ee8cce70">
<br><br>

- Located in the `addons/Wwise` directory are all the pertinent files related to the integration, including the platform-specific native libraries.

After opening the project with Wwise integrated, you may encounter importing errors in the output log of the editor. This is a known Godot issue and you may prompted to restart Godot after importing the integration for the first time.

### Step 2: Configuring Project and SoundBank Settings in Wwise

Launch the Wwise Authoring Application and the project you want to integrate into Godot.
Access the SoundBanks settings inside the Wwise Project Settings (Project->Project Settings). Here, make sure that your settings match the settings in this screenshot. The only setting that doesn’t need to match is "Enable Auto-Defined SoundBanks", if you prefer not to use that workflow. Auto-defined SoundBanks are fully supported.

<br>
<img width="800" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/141ff702-786d-4a96-9b51-e9021729981c">
<br><br>

**Important**: You'll need to generate the SoundBanks to a directory that resides inside your Godot Project. To do this, edit the `Root Output Path` and the individual `SoundBank Path` settings directly below:
<br>

<img width="700" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/9a46a3cb-fbd9-4f08-b786-31218aaef688">
<br><br>

**Important**: Enable the `Generate Header File` setting.

Generate the SoundBanks after having applied the settings described above.

### Step 3: Updating the Root Output Path setting in Godot
You can open the Godot Editor and project with Wwise integrated now.

The Wwise integration needs to know where your SoundBanks are located. Go to the Godot Project Settings and scroll down until you'll find the Wwise `Common User Settings`. Locate the `Root Output Path` setting at the top and change it to select the directory where your SoundBanks were generated.

<br>
<img width="700" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/5fbe1dda-b9f0-4302-8d0a-0b66383f4533">
<br><br>

If you've done this correct, the integration will detect the generated SoundBanks and you'll find a log entry in the Godot Output Console:

<br>
<img width="500" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/5dc587da-54c5-4ca7-9f9d-d4a80321067c">
<br><br>

### The integration setup is now complete, and by following these three steps, you have successfully set up the Wwise Integration in Godot.

Try to post your first Event by following this tutorial: https://github.com/alessandrofama/wwise-godot-integration/wiki/Posting-Events-(24.1)

### Optional: Generating Wwise IDs in Godot

The integration provides a tool that generates Wwise IDs that can be used in scripts. To use this tool, locate the Wwise Browser in the bottom dock of Godot and click on the "Generate Wwise IDs" button:


<img width="500" alt="Screenshot 2023-08-30 at 16 39 03" src="https://github.com/user-attachments/assets/74f63f8d-5974-461a-ad90-a95496cc5cbf">
<br><br>

A `wwise_ids.gd` file will be generated in `res://Wwise/resources`.