Debug mode
===
Roomod comes with a built in debug mode that enables in-game testing features and debug output. Debug mode can be enabled by setting the `DebugEnable` option in `com.dubblebrick.roomod.cfg` to true. All config files are found in `[game directory]\BepInEx\config`

Console output
---
The console can be enabled by setting `Enabled` under the `Logging.Console` section in `BepInEx.cfg` to true. This will show live Unity output as well as any messages from BepInEx plugins. (Note: To see debug output, you may need to add "Debug" to the `LogLevels` option in the same section). You can use this debug channel with `RoomodBase.Log()`.

Accelerated Hints
---
By pressing the fast hints keybind (default: H), you can enable a leftover debug feature in all of the games that sets all hint timers to 1 second. This timer change persists until the next load transition.