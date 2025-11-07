[WIP]

# Languages

### Declaration

    public static class Languages

Inheritance: [System.Object][1] -> Languages

The Languages class contains methods for checking the game's language settings.

### Methods

InvalidLocalizationException
===

Defines an exception for issues with custom localization dictionaries.

### Declaration

    public class InvalidLocalizationException : IOException

Inheritance: [System.Object][1] -> [System.Exception][2] -> [System.IO.IOException][3] -> InvalidLocalizationException

### Constructors

    public InvalidLocalizationException(string message, string source)

- `message` - The main exception message.
- `source` - The file or localization key that resulted in this exception

[1]: https://learn.microsoft.com/en-us/dotnet/api/system.object?view=netframework-3.5
[2]: https://learn.microsoft.com/en-us/dotnet/api/system.exception?view=netframework-3.5
[3]: https://learn.microsoft.com/en-us/dotnet/api/system.io.ioexception?view=netframework-3.5
