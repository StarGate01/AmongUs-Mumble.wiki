Download the latest compatible release from https://github.com/StarGate01/AmongUs-Mumble/releases/ , or build it yourself. Drop the `winhttp.dll` file into the same directory as the `Among Us.exe` program (see [this explanation](https://github.com/StarGate01/AmongUs-Mumble/issues/1#issuecomment-723373278) if you are confused). 

If you don't have the `Visual C++ Redistributable for Visual Studio 2015` installed, get it from https://www.microsoft.com/en-us/download/details.aspx?id=48145 . Choose the x86 version, even if your PC is 64 bit.

 If the path Mumble was installed to is not `C:\Program Files\Mumble\mumble.exe` (if you installed the 64 bit version), you have to specify it by editing the Steam launch options of Among Us, for example like this: `-m "C:\Program Files (x86)\Mumble\mumble.exe"` if you installed the 32 bit version on a 64 bit system. Or you can change it in the configuration file.

## Mod configuration

Use the generated file `ProximityConfig.ini` for configuration. The default state is this:

```
; AmongUs-Mumble

; Mumble executable path
mumble="C:\Program Files\Mumble\mumble.exe"

; Disable logging to the console
no-log-console=false

; Disable logging to a file
no-log-file=false

; Path to the log file
log-file-path="ProximityLog.txt"

; Log verbosity
log-verbosity=3

; Enable directional audio
directional-audio=false
```

## Mumble configuration

Install Mumble (Tested: Version 1.3.3) if you have not already: https://www.mumble.info/downloads/ .

In Mumble, the proximity audio options have to be enabled and configured beforehand:
 - Run `Configure -> Audio Wizard` and configure your Headset
 - Enable `Plugins -> Options -> Link to Game and Transmit Position`
 - Enable `Plugins -> Plugins -> Link v1.2.0` if its not already (note that the version can differ)
 - Enable `Audio Output -> Interface -> Positional Audio`
 - Set `Audio Output -> Positional Audio -> Minimum Distance` to 1.0m (lowest setting)
 - Set `Audio Output -> Positional Audio -> Maximum Distance` to something between 2m and 6m - or even more, according to your preferences
 - Set `Audio Output -> Positional Audio -> Minimum Volume` to 0% (lowest setting)
 
Then run the game and observe the output of the console window (if you run the game in full screen, you might want to tab out or switch to windowed mode). Ensure that the mumble binary path is correct. Mumble should notify when the game connects.

Other Notes & Tips:
- To uninstall, just delete/move `winhttp.dll`.