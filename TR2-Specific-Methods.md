These methods are only available in the TR2 extension for Roomod, as they interact with features exclusive to The Room Two.

RegisterTypewriterResponse
---

**Declaration**

    public static void RegisterTypewriterResponse(string keyword, string response)

This method registers a keyword that the typewriter will listen for. When any keyword is entered on the typewriter, a cutscene will initialize in which the typewriter types out the corresponding response.

The base game has 4 typewriter keywords: INFINITY, VOYAGE, ENDLESS, and HOPE. If you want to change these keywords or their responses, avoid using this method; instead, simply overwrite the message data: `SEA_INFINITY`, `SEA_VOYAGE`, `SEA_ENDLESS`, or `SEA_HOPE` for the keywords, and `SEA_INFINITY_RESPONSE`, `SEA_VOYAGE_RESPONSE`, `SEA_ENDLESS_RESPONSE`, or `SEA_HOPE_RESPONSE` for the responses.

<img src="https://github.com/dubblebrick/Roomod/blob/main/wiki_img/typewriter-demo.png?raw=true" width="75%" alt="Typewriter example"/>

**Parameters**

- `keyword` - The keyword the typewriter will listen for. It must be a single word.
- `response` - The string the typewriter will respond with.

Both parameters accept localization keys.
