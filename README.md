# Slay the Spire 2 Mod Guide

Updated 3/29/2026

Less of a guide, but more of a reference.

## Required downloads

- Megadot (Editor + Export Templates): https://megadot.megacrit.com/
  - This is a cutom Godot version. It will be referenced as "Godot".
- .NET 9.0 SDK: https://dotnet.microsoft.com/en-us/download/dotnet/9.0
- A text editor: https://code.visualstudio.com/

## Slay the Spire 2 Directory

Find it by:

Right click the game in Steam > Manage > Browse local files

- `C:\Program Files (x86)\Steam\steamapps\common\Slay the Spire 2`

In here you will:
- Find `sts2.dll` in a location like `./data_sts2_windows_x86_64/sts2.dll` (required to create mods)
- End up putting your `mods` folder

## Final mod output and expectations

- You will have a mods folder in you Slay the Spire 2 directory:
  - Example: `C:\Program Files (x86)\Steam\steamapps\common\Slay the Spire 2\mods`
- Your mod will have its own directory in that, with the following files. They must all have the same base name.

```
...mods/
├─ ExampleMod/
│  ├─ ExampleMod.json
│  ├─ ExampleMod.pck
│  ├─ ExampleMod.dll
```

- When you open Slay the Spire 2 with your mods folder correctly set up, the game will ask if you meant to load mods (the first time). In the game's general settings, you will have a "Mod Settings" button.

## Building your first mod

### Setting up Godot

First, run the .NET SDK installer. (This will make sure your `.csproj` file is generated, restart Godot if you forgot this step!)

Open Megadot (Godot) and create a project. Use the default renderer, Forward+. Remember the name of your project - consider using `ExampleMod` for this guide.

Go to Editor > Editor Settings. Search for `dotnet/editor/external_editor`. Change the value of "External Editor" to Visual Studio Code.

Copy `sts2.dll` (see Slay the Spire 2 directory above) into the project. The easiest way to do this is just drag and drop the file into the Godot window. You won't see it right away after you've done this, but it will be visible in VSCode (next step).

### Create the mod

In the Godot file tree (bottom left), right click and select "New script". Change the language to C#. Name the script whatever you would like.

Double click the new script. It should open in VSCode.

Now verify the following files are listed in the file system (we're not changing them yet - we just want to make sure they are present).

- `sts2.dll`
- a `.csproj` file (should be the name of your project, like `ExampleMod.csproj`)

Edit your new script with the following (credit [jiegec](https://github.com/jiegec/STS2FirstMod)):

```cs
using Godot;
using MegaCrit.Sts2.Core.Modding;
using MegaCrit.Sts2.Core.Logging;

namespace ExampleMod;

[ModInitializer("ModLoaded")]
public static class ExampleMod {
    public static void ModLoaded() {
        Log.Warn("MOD FINISHED LOADING");
    }
}
```

Now open your `.csproj` file and replace it with this:

```xml
<Project Sdk="Godot.NET.Sdk/4.5.1">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <OutputPath>.builds</OutputPath>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="sts2">
      <HintPath>sts2.dll</HintPath>
    </Reference>
  </ItemGroup>
</Project>
```

Create a new file, `ExampleMod.json`, with the following fields. Change the values as needed.

```json
{
  "id": "ExampleMod",
  "pck_name": "ExampleMod",
  "name": "ExampleMod",
  "author": "your_name",
  "description": "",
  "version": "1.0.0",
  "has_pck": true,
  "has_dll": true,
  "affects_gameplay": false,
}
```

Set up a mod image. Create an `ExampleMod` folder, and put a PNG in there named `mod_image.png`.

### Setting up the export

Go to Project > Export

Add new export presets - add from file, and select the export preset file downloaded earlier (`megadot-4.5.1-m.9-mono-export-templates.tpz`).

Go to Project > Export again. Select Windows.

In Options, make sure "Emabed PCK is **OFF**.

In Resources:

- Change Export mode to "Export selected resources and dependencies"
- Select your "ExampleMod" directory only

Click "Export PCK/ZIP..." and name your export `ExampleMod.pck` (not `.zip`).

### Copy files into your mods directory

In your Slay the Spire 2 directory, create a `mods` directory if you haven't already.

Create a new folder in your `mods` directory, `ExampleMod`.

Copy the following files from your Godot project to your `mods/ExampleMod` directory:

- `ExampleMod.json`
- `ExampleMod.pck`
- `.build/ExampleMod.dll` -> `ExampleMod.dll`

Your final mods folder should look like this:

```
...mods/
├─ ExampleMod/
│  ├─ ExampleMod.json
│  ├─ ExampleMod.pck
│  ├─ ExampleMod.dll
```

### Running the mod

First, in Godot, go to Debug > Keep Debug Server Open, and make sure it is checked.

In Steam, right click Slay the Spire 2 > Properties > Launch options, and put `--remote-debug tcp://127.0.0.1:6007`.

Launch the game. If this is your first time loading a mod, you should get a warning indicating so. In game, go to Settings > Mod Settings and select your mod. You should see your `mod_image.png`.

Back in Godot, you should see all the logs. Search for `MOD FINISHED LOADING` to verify your mod loaded.

## References

Thanks to these folks for the pointers!

- https://github.com/jiegec/STS2FirstMod
- https://github.com/doctornoodlearms/TemplateMod
- https://www.reddit.com/r/slaythespire/comments/1rm5gvg/sts2_early_access_mod_guide/
- https://www.reddit.com/r/slaythespire/comments/1rxmk5t/mods_not_loading_after_update_v0991/
