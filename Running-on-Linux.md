## The guide is targeted towards Steam Deck users running on SteamOS 3.4.6, while this should also work on some other linux OSes, if it does not, check [Running on Linux (Wine)](https://github.com/thesupersonic16/HedgeModManager/wiki/Running-on-Linux-(Wine)), and report any issues in [#219](https://github.com/thesupersonic16/HedgeModManager/issues/219).

# Table of Contents
- [Introduction](#introduction)
- Installing HedgeModManager
  - [Installing Bottles](#installing-bottles)
  - [Setting up permissions (Flatpak)](#setting-up-permissions-flatpak)
    - [Using Flatseal](#using-Flatseal)
    - [Using the CLI](#using-the-cli)
  - [Setting up the prefix](#setting-up-the-prefix)
- Installing mod loader dependencies
- [Troubleshooting](#troubleshooting)

## Introduction
Due to HedgeModManager and it's mod loaders using advanced Windows libraries, installing and running on Linux can be fairly difficult.

In this guide, Bottles will be used, however you can be creative by using other Windows compatibility software. Please be aware there is essentially two stages, the manager (HedgeModmanager) and the mod loader (e.g. HE2ML). At the time of writing this, manual work is needed for all 64-bit games (Forces and newer) on the mod loader stage.

This guide also assumes you have some knowledge with Linux and will beable to work your way around differences using common sense especially when not using the Steam Deck.

## Installing Bottles
There are many ways to install bottles, I would recommend using the Discover GUI for its ease of use.

TODO: Add more information on installing Bottles.

## Setting up permissions (Flatpak)
If you are using flatpak which will likely be the case when using the Steam Deck, permissions will need to be set so Bottles and HedgeModManager can access your Steam files and all of the games.

This can be done in two ways, flatseal and through the command line (CLI)

### Using Flatseal
TODO: Add some stuff

### Using the CLI
The following will allow Bottles to access your home directory and any files in the "/run/media" directory like SD cards. 
```sh
flatpak override --user --filesystem="home" com.usebottles.bottles
flatpak override --user --filesystem="/run/media" com.usebottles.bottles
```

## Setting up the prefix
Setting up the prefix (bottle) through the GUI is fairly straightforward. A configuration file is provided in the repo to make installing eaiser.

TODO: Add images.

1. Download the [Bottles configuration file](https://github.com/thesupersonic16/HedgeModManager/raw/rewrite/Linux/HedgeModManager.yml) and [HedgeModManager](https://github.com/thesupersonic16/HedgeModManager/releases/latest) and save it anywhere that Bottles can access.
2. Once the Bottles GUI is opened, click the `+` on the top left, or if you have no bottles, you can also click the big coloured button in the centre.
3. For the Bottle Name, give it a name like `HedgeModManager`.
4. For the Environment, make sure Custom is selected.
5. Scroll down and for Configuration, make sure to select the HedgeModManager.yml file you downloaded from the first step.
6. Press the Create button, and wait for all the dependencies to install, this can take a while.
7. After the bottle is created, select it, and press `Add Shortcuts...`
8. Select the HedgeModManager.exe file you downloaded from the first step.
9. Make sure the name of the program matches exactly `HedgeModManager`
10. Press the play icon to start HedgeModManager

## Troubleshooting
Hope you solve your issue.


