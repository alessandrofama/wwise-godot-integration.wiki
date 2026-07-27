- Add the **Web** platform in the **Platform Manager** within Wwise Authoring. (Shift+Alt+P)

- Regenerate SoundBanks for this new platform.

- Enable the **Extension Support** option in the Web Export settings (Godot). This is required for the integration to function correctly.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/0d08bb18-439f-4018-81c2-dfd19fa9baf8" />

- You can export the project with either **Thread Support enabled or disabled**. In both cases, Wwise runs in single-threaded mode and uses the `Emscripten_st` variant of the Wwise libraries.

- For the Wwise runtime to work properly, it must be embedded in a web page running in a **secure context**, which is required to enable `SharedArrayBuffer` support. The HTTP server must set the following response headers for the top-level document that hosts the Wwise application:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

- The Web integration includes the following plugins by default: AkConvolutionReverb, Reflect, SoundSeed Air, SoundSeed Grain, Mastering Suite, and Impacter.
