These methods are only available in the TR2 extension for Roomod, as they interact with features exclusive to The Room Two.

RegisterTypewriterResponse
---

**Declaration**

    void RegisterTypewriterResponse(string keyword, string response)

This method registers a keyword that the typewriter will listen for. When any keyword is entered on the typewriter, a cutscene will initialize in which the typewriter types out the corresponding response.

[image TBA]

**Parameters**

- `keyword` is the keyword the typewriter will listen for. It must be a single word.
- `response` is the string the typewriter will respond with.

Both parameters accept localization keys.
