## Plugins support

The integration supports all factory plugins and the premium that can be installed through the Wwise Launcher. The integration will automatically detect which Plugins are used in the project and handle the loading and export process in the Godot Engine.

## Using custom plugins
The integration also detects custom plugin usage in your project. In this case you'll have to copy the shared library of the sound engine plugin to the dedicated DSP directory in the integration:

Editor Example:

```
addons\Wwise\native\lib\win64\editor\profile\DSP
```

