## The guide is targeted towards Steam Deck users running on SteamOS 3.4.6, while this should also work on some other linux OSes, if it does not, check [Running on Linux (Wine)](https://github.com/thesupersonic16/HedgeModManager/wiki/Running-on-Linux-(Wine)), and report any issues in [#219](https://github.com/thesupersonic16/HedgeModManager/issues/219).

# Table of Contents
- [Introduction](#introduction)
- Installing HedgeModManager
  - [Installing Bottles](#installing-bottles)
  - [Setting up permissions (Flatpak)](#setting-up-permissions-flatpak)
    - [Using Flatseal](#using-Flatseal)
    - [Using the CLI](#using-the-cli)
  - [Setting up the prefix](#setting-up-the-prefix)
- [Installing mod loader dependencies](#installing-mod-loader-dependencies)
  - [Method 1: Using protontricks](#method-1-using-protontricks)
  - [Method 2: Symlinking Hedge Mod Manager dependencies](#method-2-symlinking-hedge-mod-manager-dependencies)
  - [Method 3: Extracting dependencies from an archive](#method-3-extracting-dependencies-from-an-archive)
- [Setting up launch options](#setting-up-launch-options)
- [Troubleshooting](#troubleshooting)

## Introduction
Due to HedgeModManager and it's mod loaders using advanced Windows libraries, installing and running on Linux can be fairly difficult.

In this guide, Bottles will be used, however you can be creative by using other Windows compatibility software. Please be aware there is essentially two stages, the manager (HedgeModmanager) and the mod loader (e.g. HE2ML). At the time of writing this, manual work is needed for all 64-bit games (Forces and newer) on the mod loader stage.

This guide also assumes you have some knowledge with Linux and will beable to work your way around differences using common sense especially when not using the Steam Deck.

## Installing Bottles
There are many ways to install bottles, I would recommend using the Discover GUI for it's ease of use.

TODO: Add more information on installing Bottles.

## Setting up permissions (Flatpak)
If you are using flatpak which will likely be the case when using the Steam Deck, permissions will need to be set so Bottles and HedgeModManager can access your Steam files and all of the games.

This can be done in two ways, flatseal or through the command line interface (CLI)

### Using Flatseal
TODO: Add some stuff

### Using the CLI
The following code will allow Bottles to access your home directory and any files in the "/run/media" directory like SD cards.
```sh
flatpak override --user --filesystem="home" com.usebottles.bottles
flatpak override --user --filesystem="/run/media" com.usebottles.bottles
```
Paste the code above into the terminal.

## Setting up the bottle
Setting up the bottle (prefix) through the GUI is fairly straightforward. A configuration file is provided within the repo to make installing eaiser.

TODO: Add more images.

1. Download the [Bottles configuration file](https://github.com/thesupersonic16/HedgeModManager/raw/rewrite/Linux/HedgeModManager.yml) and [HedgeModManager](https://github.com/thesupersonic16/HedgeModManager/releases/latest) and save them anywhere that Bottles can access. We do **not** recommend storing any of these files within game folders.
2. Open the Bottle GUI, Once the GUI has opened, click the `+` on the top left, or if you have no bottles, you can also click the big coloured button in the centre.
![image](https://github.com/thesupersonic16/HedgeModManager/assets/25761885/f825870f-90ee-4ad2-991e-e80a2057e1e1)
3. For the Bottle Name, give it a name like `HedgeModManager`.
4. For the Environment, make sure Custom is selected.
![image](https://github.com/thesupersonic16/HedgeModManager/assets/25761885/9b1053a7-92f1-495d-85b3-6235f28ce45f)
5. Scroll down and for Configuration, make sure to select the `HedgeModManager.yml` file you downloaded from the first step.
![image](https://github.com/thesupersonic16/HedgeModManager/assets/25761885/de826ffb-f48e-4b0e-8136-93d8de15ecdc)
6. Press the Create button, and wait for all the dependencies to install, this can take a while.
![image](https://github.com/thesupersonic16/HedgeModManager/assets/25761885/4213d071-c293-4157-a95c-29b7aa12d77f)
7. After the bottle is created, select it, and press `Add Shortcuts...`
![image](https://github.com/thesupersonic16/HedgeModManager/assets/25761885/59f0284f-4c9e-4757-958b-cfa2c774e267)
8. Select the HedgeModManager.exe file you downloaded from the first step.
9. Make sure the name of the program matches exactly `HedgeModManager`
10. Press the play icon to start HedgeModManager

## Installing mod loader dependencies
At the time of writing the built-in libraries from Proton are not compatible with the mod loaders, meaning installation of .NET Framework will be required for all 64-bit games (Forces and newer)

There are currently multiple ways to install the framework, you should only need to follow any one method only.

### Method 1: Using protontricks
TODO: Figure out if this method even still works.

### Method 2: Symlinking Hedge Mod Manager dependencies
TODO: Write steps.

Notes:
- The following files need to be symlinked:
  - windows/Microsoft.NET
  - windows/system32/mscoree.dll
  - windows/system32/ucrt*
  - windows/system32/vcrun*
- One way to create symlinks is using the `Link Here` option

### Method 3: Extracting dependencies from an archive
[windows.7z](https://cdn.discordapp.com/attachments/417175057673224204/1122050506462855249/windows.7z)

This method works by manually copying over the required libraries from another system.

Steps:
1. Locate the game's prefix. Usually located in `~/.local/share/Steam/steamapps/compatdata/<GAMEID>/pfx`
2. Enter the drive_c folder then the `windows` folder and delete or rename the `Microsoft.NET` folder
3. Download the archive and extract the `windows` folder into the `drive_c` folder in the prefix

TODO: Check if step 2 is needed.

## Setting up launch options
You will need to set up launch options in order for the mod loader to be picked up by Proton.
1. Right click the game on Steam.
2. Select Properties -> Launch Options.
3. For Generations/Lost World, enter `WINEDLLOVERRIDES='dinput8.dll=n,b' %command%` as the command.
4. For Forces/PPT2/SCU/Frontiers, enter `WINEDLLOVERRIDES='d3d11.dll=n,b' %command%` as the command.

## Troubleshooting
Hope you solve your issue.


