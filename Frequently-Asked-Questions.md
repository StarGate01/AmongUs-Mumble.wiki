Who has to install this mod?
 - Everyone client in the lobby.

Does this work on mobile (Android / iOS)?
 - No. It might however be possible to implement a similar hooking mechanism on rooted / jailbroken devices. This would require a mobile Mumble client which is capable of the Mumble Link API. When all baseline features are implemented, I might look into this. When Among Us eventually becomes open source software, this change of course becomes triveal. Android progress is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/8).
 
Does this work on Linux / OSX?
 - Not yet. As there is no native build of the game (runs via Proton), the native OS IPC methods cant be used, which complicates the whole thing. But it is planned for the future. Linux progress is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/4).
 - However, a small fake client is provided, which just sets your ingame position to `(0, 0)`.

Why are you releasing this codebase? Hackers will use it to ruin the game!
 - (1) They already do, I have not invented something totally new here. Maybe try playing only with people you know. (2) Trust in this kind of software can only be achieved by open sourcing it. (3) It might lead to more cool mods by the community.
 
Somebody could just turn up the sliders in Mumble and listen to the whole map!
 - Yes. This tool is intended to be used by a group of friends who all play fair. A fix for this is tracked [here](https://github.com/StarGate01/AmongUs-Mumble/issues/9)