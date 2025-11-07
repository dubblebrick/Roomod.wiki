These methods are available in all extension modules. Since they directly interface with the game, they are located in the corresponding extension module rather than the base module. Some methods have slight differences across games due to differences in the implementation of the corresponding feature between the games.

CreateMessageBox
===

Creates a message box on screen. The message box will remain until the player clicks, and as a result it locks their inputs until they do so.

TR1
---

**Declaration**

    public static void CreateMessageBox(string text)

<img src="https://github.com/dubblebrick/Roomod/blob/main/wiki_img/tr1_messagebox.jpg?raw=true" alt="TR1 message box" width="75%"/>

**Parameters**

- `text` - The string to display in the message box. Accepts localization keys.

TR2/TR3
---

**Declaration**

    public static void CreateMessageBox(string text, MessageBox.BoxPosition position = MessageBox.BoxPosition.Bottom)

**Parameters**

- `text` - acts the same as in TR1.
- `position` - A value from the `MessageBox.BoxPosition` enum, which contains the values `Top`, `Middle`, and `Bottom`, each corresponding to a different vertical position on the screen:


[49% width is the largest the images can be to fit on the same line]: #

<img src="https://github.com/dubblebrick/Roomod/blob/main/wiki_img/boxposition-bottom.png?raw=true" width="49%" alt="BoxPosition.Bottom"/> <img src="https://github.com/dubblebrick/Roomod/blob/main/wiki_img/boxposition-middle.png?raw=true" width="49%" alt="BoxPosition.Middle"/>

`BoxPosition.Top` is unimplemented and acts identically to `BoxPosition.Bottom`.

CreateTutorialPopup
===

Creates a "Tutorial" popup at the top of the screen, which will remain for a specified amount of time. Due to only TR3 having support for custom titles on tutorial popups, that version of the method has an additional parameter.

TR1/TR2
---

**Declaration**

    public static void CreateTutorialPopup(string text, float time = 8f)

- `text` - The main text of the tutorial popup. Accepts localization keys.
- `time` - The amount of time, in seconds, the popup will remain on screen for.

TR3
---

**Declaration**

    public static void CreateTutorialPopup(string text, float time = 8f, string title = "HUD_TUTORIAL_TITLE")

**Parameters**

- `text` and `time` - identical to those in the TR1/TR2 version of the method.  
- `title` - A string that is displayed on the top of the popup as seen below. Accepts localization keys.

[image TBA]

RegisterHintSet
===

**Declaration**

    public static void RegisterHintSet(string hintRoot, HintManager.eHintSpeed speed)

Creates and registers a set of hints, which will be displayed to the player in order with a fixed amount of time between them.

**Parameters**

- `hintRoot` - The base of all localization keys for the hint set. Hint sets must use localization keys and cannot use raw strings. Each key should be formatted as `HINT_ROOT_H#`, where `HINT_ROOT` is the root passed into this parameter and `#` is the hint index, beginning at 1.
- `speed` - The time it takes to show the hint. The `eHintSpeed` enum contains 3 values: `Slow`, `Medium`, and `Fast`. Slow hints take 90 seconds for the first hint, medium hints take 60 seconds, and fast hints take 30 seconds. Each hint after the first takes half as much time (45 seconds, 30 seconds, or 15 seconds, respectively).

[image TBA]

