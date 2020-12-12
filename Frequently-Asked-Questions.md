Who has to install this mod?
 - Every client in the lobby.

How do I open/close the GUI?
 - Use the overlay button or press `DEL`.

Does this work on mobile (Android / iOS)?
 - No. It might however be possible to implement a similar hooking mechanism on rooted/jailbroken devices. This would require a mobile Mumble client that is capable of the Mumble Link API. When all baseline features are implemented, I might look into this. When Among Us eventually becomes open source software, this change of course becomes trivial. Android progress is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/8).
 
Does this work on Linux / OSX?
 - Not yet. As there is no native build of the game (runs via Proton), the native OS IPC methods cant be used, which complicates the whole thing. But it is planned for the future. Linux progress is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/4).
 - However, a small fake client is provided, which just sets your in-game position to `(0, 0)`.

Why are you releasing this codebase? Hackers will use it to ruin the game!
 - (1) They already do, I have not invented something totally new here. Maybe try playing only with people you know. (2) Trust in this kind of software can only be achieved by open-sourcing it. (3) It might lead to more cool mods from the community.
 
Somebody could just turn up the sliders in Mumble and listen to the whole map!
 - Yes. This tool is intended to be used by a group of friends who all play fair. A fix for this is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/9)

How do I make my own mumble server?
 - Look into murmur: https://wiki.mumble.info/wiki/Running_Murmur. We are willing to step you through the process or answer any questions you may have.

Common Problems Checklist:
- Are you running the correct game version for your download? ***Check again*** (Top-left of the main menu).
- It does NOT work on mobile (as of the time of writing).
- Does everyone you are playing with have it installed?
- Did you enable `Link v1.2` under Configure > Settings > Plugins?
- Did you enable `Link to Game and Transmit Position` under Configure > Settings > Plugins?
- Did you enable `Positional Audio` under Configure > Settings > Audio Output?
- Did you put `winhttp.dll` in the same folder as `Among Us.exe`?
- Make sure you didn't rename `winhttp.dll` - It needs to be called EXACTLY that.
- Are you in the same mumble channel and same lobby/game as who you're testing with?
- Do you have your mumble location set correctly in the config file?