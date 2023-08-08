## General Build instructions

To build the GDExtension library for this project, we use SCons, a flexible and cross-platform software construction tool. Follow the general build instructions below to compile the library.

1. Open a command prompt/terminal and navigate to the `addons/Wwise/native` directory of the project.
2. Execute the following command to build the library:

```
scons platform=macos target=template_debug wwise_sdk=/Applications/Audiokinetic/Wwise\ 2022.1.4.8202/SDK
```

The command requires the following compilation parameters:

* `platform`: Specify the target platform, such as `windows`, `macos`, `linux`, `android`, or `ios`.
* `target`: Choose between `template_debug` or `template_release`.
* `wwise_sdk`: Provide the path to the directory that contains the SDK folder installed from the Wwise Launcher.

Optional parameters include:
* `asserts`: Set it to `true` or `false` to enable or disable `AKASSERT` checks in the code. Only works in combination with the `template_debug` parameter.
* `dev_build`: Build a library with debug symbols and no optimizations. The `template_debug` libraries in the GitHub releases use `dev_build` by default.

## Android Build Instructions

For Android builds, you need to specify the `ANDROID_NDK_ROOT` and `arch` parameters. Use the following command:

```
scons platform=android target=template_debug ANDROID_NDK_ROOT=$ANDROID_NDK_LATEST_HOME arch=arm64 wwise_sdk=/Applications/Audiokinetic/Wwise\ 2022.1.4.8202/SDK 
```

## iOS Build Instructions
When building the library for iOS, you can optionally pass the `ios_min_version` parameter to SCons, specifying a minimum iOS version for the library. Use the following command:

```
scons platform=ios target=template_debug arch=arm64 ios_min_version=11.0 wwise_sdk=/Applications/Audiokinetic/Wwise\ 2022.1.4.8202/SDK 
```

## Plugins

The integration supports all factory plugins and the following premium plugins:

| Plugin | Compilation Parameter | Supported Platforms |
|-|-|-|
| Reflect | reflect | All
| Motion | motion | Windows
| Convolution | convolution | All
| SoundSeed Air + SoundSeed Impact | soundseed_air_impact | All
| SoundSeed Grain | soundseed_grain | All
| Impacter | impacter | All
| Mastering Suite | mastering_suite | All

Add the plugins separated by comma as a compilation parameter to SCons (example):

```
scons target=target_release platform=windows wwise_sdk="%WWISESDK%" plugins=convolution,reflect,motion
```