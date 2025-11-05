These methods are available in all extension modules. Since they directly interface with the game, they are located in the corresponding extension module rather than the base module.

# CreateMessageBox

**Declaration**

    void CreateMessageBox(string text, MessageBox.BoxPosition position)

Creates a message box at the specified position. The message box will remain until the player clicks, and as a result it locks their inputs until they do so.

[image TBA]

**Parameters**

- `text` can be either a plain string, which will be directly displayed, or a localization key, which will result in the corresponding message for the current language being displayed. See the [Messages and Text](messages-and-text) guide page for details on how to create or modify localization keys.
- `position` is a value from the `MessageBox.BoxPosition` enum, which contains the values `Top`, `Middle`, and `Bottom`, each corresponding to a different vertical position on the screen:

[images TBA]

# CreateTutorialPopup

Creates a "Tutorial" popup at the top of the screen, which will remain for a specified amount of time. Due to only TR3 having support for custom titles on tutorial popups, that version of the method has an additional parameter.

## TR1/TR2

**Declaration**

    void CreateTutorialPopup(string text, float time)

- `text` can be either a plain string, which will be directly displayed, or a localization key, which will result in the corresponding message for the current language being displayed. See the [Messages and Text](messages-and-text) guide page for details on how to create or modify localization keys.
- `time` determines the amount of time, in seconds, the popup will remain on screen for. This parameter is optional, and defaults to a value of 8.

## TR3

**Declaration**

    void CreateTutorialPopup(string text, float time, string title)

**Parameters**

- The `text` and `time` parameters are identical to those in the TR1/TR2 version of the method.  
- `title` is another string or localization key, which is displayed on the top of the popup as seen below. This parameter is optional, and defaults to the localization key `HUD_TUTORIAL_TITLE`.

[image TBA]

# RegisterHintSet

**Declaration**

    void RegisterHintSet(string hintRoot, HintManager.eHintSpeed speed)

Creates and registers a set of hints, which will be displayed to the player in order with a fixed amount of time between them.

**Parameters**

- `hintRoot` is the base of all localization keys for the hint set. Hint sets must use localization keys and cannot use raw strings. Each key should be formatted as `HINT_ROOT_H#`, where `HINT_ROOT` is the root passed into this parameter and `#` is the hint index, beginning at 1.
- `speed` is the time it takes to show the hint. The `eHintSpeed` enum contains 3 values: `Slow`, `Medium`, and `Fast`. Slow hints take 90 seconds for the first hint, medium hints take 60 seconds, and fast hints take 30 seconds. Each hint after the first takes half as much time (so 45 seconds, 30 seconds, or 15 seconds, respectively).
