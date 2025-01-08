## Plugin support

The integration supports all factory plugins, as well as premium plugins that can be installed through the Wwise Launcher. It automatically detects which plugins are used in your project and handles both loading and export processes in the Godot Engine.

## Using custom plugins
The integration also detects custom plugins in your project. If you are using a custom plugin, you must copy the plugin’s shared library into the dedicated DSP directory within the integration. For example, in the Editor:

```
addons\Wwise\native\lib\win64\editor\profile\DSP
```

For export with debug enabled:

```
addons\Wwise\native\lib\win64\template_debug\profile\DSP
```

For release exports:

```
addons\Wwise\native\lib\win64\template_release\release\DSP
```