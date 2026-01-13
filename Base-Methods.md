These methods are available in the `RoomodBase` class, and provide functionality that applies to all games.

RegisterCustomLocalization
===

**Delcaration**

    public static void RegisterCustomLocalization(Languages.Language lang, string path)

Registers a custom localization dictionary from a file for the given language. Multiple dictionaries can be registered per language. If multiple dictionaries include the same localization key, priority is given to the one that was registered first. See [Localization Dictionaries][1] for details on how to create a localization dictionary.

**Parameters**

- `lang` - A value from the [Languages.Language][3] enum, indicating which language the localization dictionary corresponds to.
- `path` - The file path from the plugins folder (`[game directory]\BepInEx\plugins`) to the file containing the dictionary.

**Exceptions**

[InvalidLocalizationException][2] - if any key-value pairs in the specified file were formatted incorrectly.

TryGetCustomLocalization
===

**Declaration**

    public static bool TryGetCustomLocalization(Languages.Language lang, string key, out string value)

Searches all custom localization dictionaries for a localization key.

Using this method to check a localization key is discouraged, as `Localization.Get()` (TR1) or `Localization.instance.Get()` (TR2/TR3) will automatically use the current language setting in-game and also search the original game's localization data.

**Parameters**

- `lang` - A value from the [Languages.Language][3] enum, indicating which language's localization dictionaries to search.
- `key` - The localization key to search for.
- `value` - When this method returns, contains the value associated with the specified key. If multiple dictionaries define a value for the specified key, priority is given to the earliest registered. If no match was found, contains an empty string.

**Returns**

Boolean - `true` if any localization dictionary contained the specified key; `false` otherwise.

Log
===

**Declaration**

    public static void Log(string msg)

Outputs a message to the debug channel of the Unity log, but only if `DebugEnable` is set to true in the Roomod config.

**Parameters**

- `msg` - The message to print to the log.

[2]: https://github.com/dubblebrick/Roomod/wiki/exceptions#invalidlocalizationexception