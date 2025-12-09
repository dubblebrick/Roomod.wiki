These methods are only available in the TR2 extension for Roomod, as they interact with features exclusive to The Room Two.

RegisterTypewriterResponse
---

**Declaration**

    public static void RegisterTypewriterResponse(string keyword, string response)

This method registers a keyword that the typewriter in Chapter 4 will listen for. When any keyword is entered on the typewriter, a cutscene will initialize in which the typewriter types out the corresponding response.

The base game has 25 typewriter keywords (5 for the main puzzles, and the rest being easter eggs). If you want to change these keywords or their responses, avoid using this method; instead, simply overwrite the message data. They are color-coded as orange on the [localized data reference sheet](https://docs.google.com/spreadsheets/d/1t16va6qv8e2bDRM3_Y3wie7EJs7qzZ-m1qHmgjmsrpM/edit?usp=sharing).

<img src="https://github.com/dubblebrick/Roomod/blob/main/wiki_img/typewriter-demo.png?raw=true" width="75%" alt="Typewriter example"/>

**Parameters**

- `keyword` - The keyword the typewriter will listen for. It must be a single word.
- `response` - The string the typewriter will respond with.

Both parameters accept localization keys.
