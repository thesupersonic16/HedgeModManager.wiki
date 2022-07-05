This page will describe some useful information on the mod format for HedgeModManager.

# Table of Contents
- [The mod file structure](#the-mod-file-structure)
- [The mod.ini file](#the-modini-file)
  - [Main](#main)
  - [Desc](#desc)

### The mod file structure
Mods designed for HedgeModManager needs to come in the form of folders that contain the following:

- A "mod.ini" file (a file which describes your mod, as well as all it's various details).
- A "disk" folder
  - A "bb" folder (for Sonic Generations)
    - All your modified files/folders from the root of Sonic Generations' bb.cpk in their raw form.
  - A "bb2" folder (for Sonic Generations)
    - All your modified files/folders from the root of Sonic Generations' bb2.cpk in their raw form.
  - A "bb3" folder (for Sonic Generations)
    - All your modified files/folders from the root of Sonic Generations' bb3.cpk in their raw form.
  - A "sonic2013_patch_0" folder (for Sonic Lost World)
    - All your modified files/folders from the root of Sonic Lost World's sonic2013_0.cpk in their raw form.
  - A "wars_patch" folder (for Sonic Forces)
    - All your modified files/folders from the root of Sonic Forces' wars_0.cpk and wars_1.cpk in their raw form.
  - A "musashi_0" folder (for Olympic Games Tokyo 2020)
    - All your modified files/folders from the root of Olympic Games Tokyo 2020's musashi_0.cpk in their raw form.
- A "raw" folder (for Puyo Puyo Tetris 2 and Sonic Origins)
  - All your modified files/folders from the root of the raw folder in their raw form.
- A "Sonic1/2/3k/CDu" folder (for Sonic Origins)
  - All your modified files/folders from the RSDK file of the respective game in their raw form.

So long as the structure of your mod remains in this way, virtually any file in the game can be modified and released as part of your mod.

As an example, a basic Modern Sonic character mod for Sonic Generations would have a file/folder structure that goes like so:
- A "mod.ini" file
- A "disk" folder
  - A "bb3" folder
    - Sonic.ar.00
    - Sonic.arl

Alternatively, this is what that kind of mod would look like for Puyo Puyo Tetris 2:
- A "mod.ini" file
- A "raw" folder
  - A "ui" folder
    - A "cutin" folder
      - ui_cutin_2p_son.pac
      - ui_cutin_4p_son.pac

### The mod.ini file
The mod.ini file is a mod configuration file that details all the information about your mod, as well as how CPKREDIR should load the mod.

The version of the format used in the HedgeModManager is a variation on the format used in SLWModLoader and SonicGMI, with some minor changes/additions here and there.

Here's a mod.ini from a Sonic Generations mod by PTKickass:
```ini
[Main]
UpdateServer="https://raw.githubusercontent.com/PTKickass/ModUpdates/master/SonicGenerations/SonicUnleashedHUD/"
IncludeDir0="."
IncludeDirCount=1
DLLFile="UnleashedHUD.dll"

[Desc]
Title="Sonic Unleashed HUD"
Description="A Sonic Generations mod that partially ports the Sonic Unleashed HUD"
Version="1.3.2"
Date="2020/02/20"
Author="PTKickass"
AuthorURL="https://www.youtube.com/user/ENPTKickass"
```

The following is a list of the most important values that can be used in a mod.ini file:

### Main

**IncludeDir?** Specifies which folders the mod loader will load for your mod. The base of the path is your mod folder. For most mods this must point to the folder with the `disk` folder. If it's the root of your mod folder **YOU MUST USE** `.` like `IncludeDir0="."` as for example. Getting this wrong will result your mod **NOT** loading. (`?` is a Zero-based Number)
Example:
```ini
[Main]
IncludeDir0="." ; Will match to "mods/<MOD NAME>/"
IncludeDirCount=1 ; Amount of includes, if unsure keep at 1
```

**IncludeDirCount** Specifies how many folders will be included with your mod.

**UpdateServer** A URL to a directory on a HTTP or HTTPS server containing a mod_version.ini and mod_files.txt file using the SonicGMI update format.
Example:
```ini
UpdateServer="https://raw.githubusercontent.com/PTKickass/ModUpdates/master/SonicGenerations/SonicUnleashedHUD/"
```

**DLLFile** A path to the mod's DLL file. Only use this if the mod contains a dll file. If not remove this line.

**SaveFile** A path to a save file or to where you want the file save to be located. This only works if save redirection is enabled, and is recommended to be used if the mod needs a curtain progress or if the mod risks breaking save files.

### Desc

**Title** The name of your mod as shown in the manager.

**Description** A description of your mod that is shown in the description window in the manager.
Typing a "\n" in this value will indicate a new line within the manager, **which should be done to keep your mods loadable!**

**Date** The date the mod was originally created as shown in the manager.

**Author** The author(s) of the mod. **You can include multiple authors in this value!** Simply seperate the authors via a space, followed by an ampersand, and another space. (Like this: "Radfordhound & Gotta Play Fast") They will be loaded as seperate authors within the manager, allowing you to link to them seperately.

**AuthorURL** The URL(s) to the author(s) of the mod. (Such as websites, YouTube channels, and social media accounts.) **You can include multiple authors in this value!** Simply seperate the authors' URLs via a space, followed by an ampersand, and another space. (Like this: "https://www.youtube.com/user/Radfordhound & https://www.youtube.com/channel/UCZfOGBkXRKICFozWU5bE0Xg") They will be loaded as seperate URLs within the manager and automatically linked with the data contained in the "Author" value, allowing you to link to them seperately.

**URL** The URL of the mod (aka mod homepages/threads/release videos).

There are many other values that can be used in a mod.ini file, many of which are already being used in several mods. So keep an eye out for them in other released mods!