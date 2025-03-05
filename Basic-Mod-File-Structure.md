This page will describe some useful information on the mod format for Hedge Mod Manager.

# Table of Contents
- [Mod folder structure](#mod-file-structure)
- [Append archive and work (HE1ML)](#append-archive--work-folder)
- [The mod.ini file](#modini-file)
  - [[Main]](#the-main-section)
  - [[Desc]](#the-desc-section)

<br>

## Mod file structure
Mods designed for Hedge Mod Manager need to come in the form of folders that contain the following:

- **A `mod.ini` file** _(a file that describes your mod, as well as all its various details)._
- **A `disk` folder**
  - **A `bb` folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb.cpk in their raw form.
  - **A `bb2` folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb2.cpk in their raw form.
  - **A `bb3` folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb3.cpk in their raw form.
  - **A `sonic2013_patch_0` folder** _(for Sonic Lost World)_
    - All your modified files/folders from the root of Sonic Lost World's sonic2013_0.cpk in their raw form.
  - **A `wars_patch` folder** _(for Sonic Forces)_
    - All your modified files/folders from the root of Sonic Forces' wars_0.cpk and wars_1.cpk in their raw form.
  - **A `musashi_0` folder** _(for Olympic Games Tokyo 2020)_
    - All your modified files/folders from the root of Olympic Games Tokyo 2020's musashi_0.cpk in their raw form.
- **A `raw` folder** _(for Puyo Puyo Tetris 2, Sonic Origins, and Sonic Frontiers)_
  - All your modified files/folders from the root of the raw folder in their raw form.
- **A `Sonic1/2/3k/CDu` folder** _(for Sonic Origins)_
  - All your modified files/folders from the RSDK file of the respective game in their raw form.
- All your modified files/folders from the root of Unleashed Recompiled's game/update/dlc folders in their raw form.

So long as the structure of your mod remains in this format, virtually any file in the game can be modified and released as part of your mod.

<br>

_For example, a basic Modern Sonic character mod for Sonic Generations would have a file/folder structure that goes like so:_
```bash
📁ModFolder
├ 📁disk
│  ├ 📁bb3
│  │  ├ Sonic.ar.00
│  │  └ Sonic.arl
└ mod.ini
```

_Alternatively, this is what that kind of mod would look like for Puyo Puyo Tetris 2:_
```bash
📁ModFolder
├ 📁raw
│  ├ 📁ui
│  │  ├ 📁cutin
│  │  │  ├ ui_cutin_2p_son.pac
│  │  │  └ ui_cutin_4p_son.pac
└ mod.ini
```

_And this is what that kind of mod would look like for Unleashed Recompiled:_
```bash
📁ModFolder
├ Sonic.ar.00
├ Sonic.arl
└ mod.ini
```
<br>

### Append Archive / Work Folder
HE1ML and Unleashed Recompiled include support for **`append archives`** and a **`work folder`** - these can contain the files that you specifically modified.

- The **Work folder** is intended to be utilized during mod development for loading raw files, eliminating the need for repacking.
- An **Append archive** is intended to be utilized when releasing and publishing mods, they should contain only the files you added or modified. Adding a **`+`** before the file name signifies that it is an append archive.

> [!NOTE]
> The work folder feature is currently exclusive to Sonic Generations and Unleashed Recompiled. There are plans to add Sonic Lost World support in the future.

_Example work folder structure:_

```bash
📁ModFolder
├ 📁work
│  ├ 📁Sonic
│  │  ├ chr_sonic_body01_dif_HD.dds
│  │  └ chr_sonic_eye_dif_HD.dds
└ mod.ini
```

_Example folder structure for using append archives with Sonic Generations:_
```bash
📁ModFolder
├ 📁disk
│  ├ 📁bb3
│  │  ├ +Sonic.ar.00
│  │  └ +Sonic.arl
└ mod.ini
```
<br>

## mod.ini file
The mod.ini file is a mod configuration file that details all the information about your mod, as well as how HE1ML should load the mod.\
The format used in the Hedge Mod Manager is a variation of the format used in SLWModLoader and SonicGMI, with some minor changes and additions.

_Here's an example from a Sonic Generations mod by PTKay:_
```ini
[Main]
UpdateServer="https://raw.githubusercontent.com/PTKay/ModUpdates/master/SonicGenerations/SonicUnleashedHUD/"
SaveFile=""
ID="ptkickass.sonicgenerations.unleashedhud"
IncludeDir0="."
IncludeDirCount=1
DependsCount=0
DLLFile="UnleashedHUD.dll"
CodeFile="UnleashedHUD.hmm"
ConfigSchemaFile="UnleashedHUD.json"

[Desc]
Author="PTKay, Skyth, brianuuu"
Title="Sonic Unleashed HUD"
Version="2.2.0"
AuthorURL="https://www.youtube.com/@PTKay_"
Date="2020/02/20"
Description="A Sonic Generations mod that partially ports the Sonic Unleashed HUD"
```
<br>

**The following is a list of the most important values that can be used in a mod.ini file:**



### The "[Main]" section

<details>
<summary><i>Click here to expand...</i></summary>

  **`UpdateServer`** - A URL to a directory on an HTTP or HTTPS server containing a mod_version.ini and mod_files.txt file using the [SonicGMI update format](https://github.com/thesupersonic16/HedgeModManager/wiki/Setup-Mod-Updates).

Example:
  ```ini
  UpdateServer="https://raw.githubusercontent.com/PTKickass/ModUpdates/master/SonicGenerations/SonicUnleashedHUD/"
  ```

**`SaveFile`** - A path to a save file or to where you want the file save to be located. This is recommended to be used if the mod needs a curtain progress or if the mod risks breaking save files.

**`ID`** - A unique identifier for your mod. If one doesn't exist, Hedge Mod Manager will generate one for you. This is used for identification with certain codes _(via the HMM library)_ and for dependencies, so it's recommended to not change it once it has been set.

**`IncludeDir#`** - Specifies which folders the mod loader will load for your mod, where `#` is replaced with a numerical value. This uses zero-index numbering, so the first one is `IncludeDir0` as opposed to `IncludeDir1`.
>**Note:** This must point to the folder containing a `disk` folder. By default, this is typically the root of the mod folder, and as such it **MUST USE** "`.`" as the value. _(Example: `IncludeDir0="."`)_\
Getting this wrong will result in your mod **NOT** loading.

Example:
```ini
IncludeDir0="." ;Will match to "mods/<MOD NAME>/"
IncludeDirCount=1 ;Amount of includes, if unsure keep at 1
```

**`IncludeDirCount`** - Specifies how many folders will be included with your mod.

**`Depends#`** - Specifies a dependency required for the mod, where `#` is replaced with a numerical value. The required formatting is `ID|Mod Name|Mod URL|Version`. `Version` can be omitted if the mod doesn't require a specific version of a dependency, but it must use version formatting (ex. `1.2` or `1.2.3`). This uses zero-index numbering, so the first one is `Depends0` as opposed to `Depends1`.

Example:
```ini
Depends0="A979D4|Direct3D 9 Ex|https://gamebanana.com/mods/50770|" ;ID|Mod Name|Mod URL|Version
Depends1="FF125998|Better FxPipeline|https://gamebanana.com/mods/50765|"
DependsCount=2 ;Amount of dependencies, if unsure keep at 0
```

**`DependsCount`** - Specifies how many dependencies the mod requires.

**`DLLFile`** - A path to the mod's DLL file. You can use multiple by separating it with a comma. Only use this if the mod contains a dll file.

**`CodeFile`** - A path to the mod's HMM file. You can use multiple by separating it with a comma. Only use this if the mod contains a hmm file.

**`ConfigSchemaFile`** - A path to the mod's config schema file. This allows you to configure the mod straight from Hedge Mod Manager. Only use this if the mod has configuration support.
</details>



### The "[Desc]" section

<details>
<summary><i>Click here to expand...</i></summary>

**`Title`** - The name of your mod as shown in the manager.

**`Description`** - A description of your mod that is shown in the description window in the manager.
Typing "`\n`" in this value will indicate a new line within the manager, **which should be done to keep your mods loadable!**

**`Date`** - The date the mod was created as shown in the manager.

**`Author`** - The author(s) of the mod.
>**Note:** You can include multiple authors in this value by separating them with `" & "` _(without the quotes)_. They'll load as separate authors within the manager, allowing you to link to them separately.\
_Example: `"Radfordhound & Gotta Play Fast"`_ 

**`AuthorURL`** - The URL(s) to the author(s) of the mod. (Such as websites, YouTube channels, and social media accounts.)
>**Note:** You can include multiple URLs in this value by separating them with `" & "` _(without the quotes)_. They'll load as separate URLs within the manager, automatically linking with the data contained in the "Author" value\
_Example: `"https://www.youtube.com/user/Radfordhound & https://www.youtube.com/channel/UCZfOGBkXRKICFozWU5bE0Xg"`_

**`URL`** The URL of the mod (aka mod homepages/threads/release videos).

Many other values can be used in a mod.ini file, plenty of which are already being used in several mods. Keep an eye out for them in other released mods!
</details>