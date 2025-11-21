This page will guide you through setting up a project for developing a plugin with Roomod.

Required downloads:
- [The latest stable release of .NET](https://dotnet.microsoft.com/en-us/download)
- [The latest version of BepInEx 5](https://github.com/BepInEx/BepInEx/releases/latest) (specifically, the Windows x86 version)
- An IDE for developing C# (this guide is written with Visual Studio 2022 in mind)
- [BepInEx development templates](https://nuget.bepinex.dev/packages/bepinex.templates/2.0.0-be.4)
- [The latest release of Roomod](https://github.com/dubblebrick/Roomod/releases/latest) corresponding to the target game.

Recommended downloads:
- A .NET decompiler, such as [dotPeek](https://www.jetbrains.com/decompiler) or [dnSpy](https://github.com/dnSpy/dnSpy/releases) (no longer maintained)
- [AssetRipper](https://assetripper.github.io/AssetRipper/articles/Downloads.html)
- Unity editor (the latest stable release should work, though you might have better results using a legacy editor corresponding to the game's Unity verison). You can download current or LTS versions [here](https://unity.com/releases/editor/archive) and legacy releases (4.x or older) [here](https://discussions.unity.com/t/early-unity-versions-downloads/927331).

You'll also need the PC version of whichever game you want to develop mods for. Modding any other version is much more difficult and not supported by Roomod.

Setting up BepInEx
---

To install BepInEx, copy the files from the BepInEx download to the game's installation directory. For the Steam version, you can access the installation directory by selecting "Options > Browse Local Files" on the game in your Steam library.

![Steam launcher showing "Browse Local Files" option](https://github.com/dubblebrick/Roomod/blob/main/wiki_img/browse-local-files.png?raw=true)

Then, launch the game to finish installing BepInEx. For The Room Three, you should be done here.

For The Room or The Room Two, the game will either crash or freeze when you launch it. To fix this, go to the BepInEx config file (located at `BepInEx\config\BepInEx.cfg`) and scroll to the `Preloader.Entrypoint` section (should be all the way at the bottom). Then, change the "Type" option from `Application` to `MonoBehaviour`. The game should now run properly.

Creating a project
---

We'll create a new project with the BepInEx 5 template. This template will already have all of the core BepInEx references, so all we'll need to add are references to other plugins (such as Roomod) or to the game's assembly. To create the project, run the below command:

    dotnet new bepinex5plugin -n <Name> -T net35 -U <UnityVer>

Replace `<Name>` with the name for your project and `<UnityVer>` with the Unity version of the game. The Unity versions for the Room games are:
- The Room: 4.5.0
- The Room Two: 5.3.4
- The Room Three: 2017.4.40

Note that the "net35" in the command is setting the build target as .NET Framework 3.5, so note that features from any later .NET versions will be unavailable. 

You can then open the `.csproj` file in your IDE of choice.

Adding references
---

In your project directory, create a directory named `lib` and copy the following files into it:
- `Assembly-CSharp.dll`, located in `[GameName]_Data\Managed` inside the game's installation directory
- `Roomod.dll`
- The appropriate Roomod extension module (i.e. `Roomod_TR1.dll`, `Roomod_TR2.dll`, or `Roomod_TR3.dll`)

You then need to add these assemblies as references in your project. Copy and paste the following into your `.csproj` file, making sure to replace both instances of "Roomod_TR1" with the correct Roomod extension.

    <ItemGroup>
        <Reference Include="Assembly-CSharp">
            <HintPath>lib\Assembly-CSharp.dll</HintPath>
        </Reference>
        <Reference Include="Roomod">
            <HintPath>lib\Roomod.dll</HintPath>
        </Reference>
        <Reference Include="Roomod_TR1">
            <HintPath>lib\Roomod_TR1.dll</HintPath>
        </Reference>
    </ItemGroup>

Finally, add Roomod as a dependency by adding the following annotation directly above your Plugin class (replace "tr1" with "tr2" or "tr3" as needed):

    [BepInDependency("com.dubblebrick.roomod.tr1")]

From here, you're ready to start developing your plugin. Consult the [BepInEx docs](https://docs.bepinex.dev/v5.4.21/api/index.html) for general plugin development information, the [HarmonyX wiki](https://github.com/BepInEx/HarmonyX/wiki) for method patching information, and the other pages here at the Roomod wiki for information pertaining to the functionality available with the framework.
