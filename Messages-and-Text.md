Custom Text Injection
===

The Room games use localization keys to easily make text change depending on the game's language setting. Roomod contains a function hook that allows you to hijack these localization keys and replace them with custom strings per language, allowing you to easily replace nearly any text in the game. Additionally, you can create your own localization keys to make custom text for multiple languages.

See [this spreadsheet](https://docs.google.com/spreadsheets/d/1t16va6qv8e2bDRM3_Y3wie7EJs7qzZ-m1qHmgjmsrpM/edit?usp=sharing) for a reference of what the localization keys correspond to in the English localization of each game.

The languages supported by the Room games are English, Spanish, French, German, Italian, and Portuguese. Additionally, The Room Three adds support for Russian and Turkish.

Localization Files
---

A localization file is a text file containing a series of key-value pairs, where the key is the localization key and the value is the string to display.

The text file should contain exactly one key-value pair per line, and these key-value pairs should be formatted like this:

    LOCALIZATION_KEY=Value

The localization key should always be formatted in `SCREAMING_SNAKE_CASE` and only contain alphanumeric characters and underscores. The value can be any string, but cannot contain newline characters or the equals sign (`=`). Both the key and the value must be at least one character long. If a key-value pair is formatted incorrectly, Roomod will throw an exception.
Here is an example of a correctly formatted key-value pair:

    HUB_SCREWDRIVER=A screwdriver

Installing Localization Files
---

To install a localization file, call the method

    Roomod.CreateCustomLocalization(Language lang, string path)

where `lang` is a value from the `Roomod.Languages.Language` enum and `path` is a string containing the path to the localization file. This path starts at `[game directory]\BepInEx\plugins`, so all localization files must be placed in that directory or a subdirectory. It is recommended to place any calls to this method in the `Awake()` method for your plugin, which runs when the game is loaded, to ensure the custom localizations are always available and to avoid duplicated custom localizations.

For example, to install a localization file for English named "English.txt" and located in a subdirectory of the plugins directory named "CustomLocalizations," the method call would look like this:

    Roomod.CreateCustomLocalization(Roomod.Languages.Language.English, "CustomLocalizations/English.txt")

Note that, if you are modding The Room Two or The Room Three, you will have to explicitly reference `Roomod.Languages`, since the games' assemblies also contain a `Languages` type and that will take priority over the one from Roomod.

Hint Paths
---

Hint paths are a series of localization keys that are used when giving hints to the player. Every key in a hint path must have the following format:

    HINT_ROOT_H#

where # is the index, beginning at 1 and counting up for each key in a hint path, and `HINT_ROOT` is the hint root, an identifier that corresponds to all of the hints as a set.

For example, The Room Three has localization keys for `LHS_DRAWER_COVER_H1` through `LHS_DRAWER_COVER_H3`, which are hints for the drawer on the table at the start of the Lighthouse chapter. The hint root in this case is `LHS_DRAWER_COVER`, and the hint set contains 3 hints.

Localization Key Conventions
---

Some conventions should be followed when creating custom localization keys to avoid overlap with other mods, and to make expanding mods simpler for other contributors.
- Keys should be prefixed with an identifier, which is usually as simple as the name of the mod (may be abbreviated if necessary, but it should remain consistent for all keys).
- If an object has both a message and a hint related to it, `_MESSAGE` should be added to the end of the message's key to denote it as the message while avoiding potential issues with key overlap.

Triggering Custom Messages
===

Message Box
---

Custom message boxes can be created at any time using the [CreateMessageBox()][1] method. Message boxes, unlike other popups in the game, wait for the player to click to dismiss the message. This means that message boxes lock the player's input until dismissed.

[image]

Tutorial/Hint popup
---

Tutorial and hint popups work very similarly to standard message boxes, with a couple of additional properties.

Tutorial popups have a title, which usually says "Tutorial," but can be easily customized to any string. This is done either by overwriting the `HUD_TUTORIAL_TITLE` localization key, or by generating the popup with a different title string (TR3 only). These popups also have a timer, which determines how long they appear on screen.

Tutorial popups can be created using the [CreateTutorialPopup()][2] method.

[image TBA]

Hint popups have a couple of extra quirks to them. They require a series of one or more keys in a path (see [Hint Paths](#hint-paths) for details on how these work), which each share a root identifier (known as the "hint root").

Hints also have a timer before they appear, which can be fast (30 seconds), medium (60 seconds), or slow (90 seconds). Each hint in a series after the first takes half as much time (so 15 seconds, 30 seconds, or 45 seconds).

To register a hint set, use the [RegisterHintSet()][3] method. The game is able to determine how many hints are in the set by simply looking at how many localization keys are defined. This will set your custom hint set as the next hint to appear.

[image TBA]

[1]: https://github.com/dubblebrick/Roomod/wiki/common-methods#createmessagebox
[2]: https://github.com/dubblebrick/Roomod/wiki/common-methods#createtutorialpopup
[3]: https://github.com/dubblebrick/Roomod/wiki/common-methods#registerhintset
