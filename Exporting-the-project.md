# Exporting the project

## Switching to the release version of the integration 

The integration ships with both debug and release versions of the Wwise GDNative plugin. By default, the debug version is activated for both editor and exported projects. To switch to the release version of the GDNative plugin, open up the provided `override.cfg` file and then change the auto-loaded ``wwise-gdnative-debug.gdns``to ``wwise-gdnative-release.gdns``:

<img width="50%" src="https://i.imgur.com/rMN9Oca.gif">

This is especially important if you plan to release and publish your game.

## Platform specific settings

### macOS

Exporting on macOS is straight forward as on Windows. 

