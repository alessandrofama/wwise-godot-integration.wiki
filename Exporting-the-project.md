## Switching to the release version of the integration 

The integration ships with both debug and release versions of the Wwise GDNative plugin. By default, the debug version is activated for both editor and exported projects so that the Wwise authoring profiler can be used. To switch to the release version of the GDNative plugin, open up the provided `override.cfg` file and then change the auto-loaded ``wwise-gdnative-debug.gdns``to ``wwise-gdnative-release.gdns``:

<img width="50%" src="https://i.imgur.com/rMN9Oca.gif">

This is especially important if you plan to release and publish your game.

## Platform specific settings

### Windows and macOS

Exporting on macOS is as straight forward as on Windows. Make sure to add `*.bnk`, `*.xml` and `*.wem` to the non-resource export filter in the Resources tab in the Export dialog:

<img width="50%" src="https://i.imgur.com/2njsGX3.png"> 

Then export the project. On macOS, SoundBanks will be copied over to usr:// once the game is launched.  

### Linux

### Android

### iOS



