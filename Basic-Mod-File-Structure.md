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

- **A "`mod.ini`" file** _(a file that describes your mod, as well as all its various details)._
- **A "`disk`" folder**
  - **A "`bb`" folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb.cpk in their raw form.
  - **A "`bb2`" folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb2.cpk in their raw form.
  - **A "`bb3`" folder** _(for Sonic Generations)_
    - All your modified files/folders from the root of Sonic Generations' bb3.cpk in their raw form.
  - **A "`sonic2013_patch_0`" folder** _(for Sonic Lost World)_
    - All your modified files/folders from the root of Sonic Lost World's sonic2013_0.cpk in their raw form.
  - **A "`wars_patch`" folder** _(for Sonic Forces)_
    - All your modified files/folders from the root of Sonic Forces' wars_0.cpk and wars_1.cpk in their raw form.
  - **A "`musashi_0`" folder** _(for Olympic Games Tokyo 2020)_
    - All your modified files/folders from the root of Olympic Games Tokyo 2020's musashi_0.cpk in their raw form.
- **A "`raw`" folder** _(for Puyo Puyo Tetris 2, Sonic Origins, and Sonic Frontiers)_
  - All your modified files/folders from the root of the raw folder in their raw form.
- **A "`Sonic1/2/3k/CDu`" folder** _(for Sonic Origins)_
  - All your modified files/folders from the RSDK file of the respective game in their raw form.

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
<br>

### Append Archive / Work Folder
_***Note: This feature is currently exclusive to Sonic Generations. There are plans to add Sonic Lost World support in the future.**_

HE1ML includes support for **`append archives`** and a **`work folder`** - these can contain the files that you specifically modified.\
The "work" folder is meant to be used during mod development, while "append archives" are meant to be used for released mods.

- The **Work folder** is intended to be utilized during mod development for loading raw files, eliminating the need for repacking.
- An **Append archive** is intended to be utilized when releasing and publishing mods, they should contain only the files you added or modified. Adding a **`+`** before the file name signifies that it is an append archive.

_Example work folder structure:_

```bash
📁ModFolder
├ 📁work
│  ├ 📁Sonic
│  │  ├ chr_sonic_body01_dif_HD.dds
│  │  └ chr_sonic_eye_dif_HD.dds
└ mod.ini
```


_Example folder structure for using append archives:_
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

  **`UpdateServer`** - A URL to a directory on an HTTP or HTTPS server containing a mod_version.ini and mod_files.txt file using the SonicGMI update format.
Example:
  ```ini
  UpdateServer="https://raw.githubusercontent.com/PTKickass/ModUpdates/master/SonicGenerations/SonicUnleashedHUD/"
  ```

**`SaveFile`** - A path to a save file or to where you want the file save to be located. This is recommended to be used if the mod needs a curtain progress or if the mod risks breaking save files.

**`ID`** - A unique identifier for your mod. If one doesn't exist, Hedge Mod Manager will generate one for you. This is used for identification with certain codes _(via the HMM library)_ and for dependencies, so it's recommended to not change it once it has been set.

**IncludeDir#** Specifies which folders the mod loader will load for your mod. The base of the path is your mod folder. For most mods, this must point to the folder with the `disk` folder. If it's the root of your mod folder **YOU MUST USE** `.` like `IncludeDir0="."` for example. Getting this wrong will result in your mod **NOT** loading. This uses zero-index numbering, so the first one is `IncludeDir0` as opposed to `IncludeDir1`.
Example:
```ini
IncludeDir0="." ;Will match to "mods/<MOD NAME>/"
IncludeDirCount=1 ;Amount of includes, if unsure keep at 1
```

**`IncludeDirCount`** - Specifies how many folders will be included with your mod.

**Depends#** Specifies a dependency required for the mod. The formatting is `ID|Mod Name|Version|Mod URL`. The `version` can be omitted if the mod doesn't require a specific version of a dependency. This uses zero-index numbering, so the first one is `Depends0` as opposed to `Depends1`.
Example:
```ini
Depends0="A979D4|Direct3D 9 Ex|https://gamebanana.com/mods/50770|"
Depends1="FF125998|Better FxPipeline|https://gamebanana.com/mods/50765|"
DependsCount=2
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

**`Date`** - The date the mod was originally created as shown in the manager.

**`Author`** - The author(s) of the mod. **You can include multiple authors in this value!** Simply separate the authors via a space, followed by an ampersand, and another space. (Like this: "Radfordhound & Gotta Play Fast") They will be loaded as separate authors within the manager, allowing you to link to them separately.

**`AuthorURL`** - The URL(s) to the author(s) of the mod. (Such as websites, YouTube channels, and social media accounts.) **You can include multiple authors in this value!** Simply separate the authors' URLs via a space, followed by an ampersand, and another space. _(Like this: "https://www.youtube.com/user/Radfordhound & https://www.youtube.com/channel/UCZfOGBkXRKICFozWU5bE0Xg")_ They will be loaded as separate URLs within the manager and automatically linked with the data contained in the "Author" value, allowing you to link to them separately.

**`URL`** The URL of the mod (aka mod homepages/threads/release videos).

There are many other values that can be used in a mod.ini file, many of which are already being used in several mods. So keep an eye out for them in other released mods!
</details>