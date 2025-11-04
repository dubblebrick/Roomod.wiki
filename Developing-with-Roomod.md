Getting Started
===

Required downloads:
- [The latest stable release of .NET](https://dotnet.microsoft.com/en-us/download)
- [The latest version of BepInEx 5](https://github.com/BepInEx/BepInEx/releases/latest) (specifically, the Windows x86 version)
- An IDE for developing C# (this guide is written with Visual Studio 2022 in mind)
- [BepInEx development templates](https://nuget.bepinex.dev/packages/bepinex.templates/2.0.0-be.4)

Recommended downloads:
- A .NET decompiler, such as [dotPeek](https://www.jetbrains.com/decompiler) or [dnSpy](https://github.com/dnSpy/dnSpy/releases) (no longer maintained)
- [AssetRipper](https://assetripper.github.io/AssetRipper/articles/Downloads.html)
- Unity editor (the latest stable release should work)

Creating a development environment
---

Create a new project with the BepInEx 5 template. This template will already have all of the core BepInEx references, so all we'll need to add are references to other plugins (such as Roomod) or to the game's assembly. To create the project, run the below command:

    dotnet new bepinex5plugin -n <Name> -T net35 -U <Unity>

where `<Name>` is the name of the plugin and `<Unity>` is the Unity version of the game. The Unity versions for the Room games are:
- The Room: 4.5.0
- The Room Two: 5.3.4
- The Room Three: 2017.3.0

You can then open the `.csproj` file in your IDE of choice.