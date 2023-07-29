### NOTE: There has been reports of SteamTinkerLaunch not working, please use the Bottles method instead. If you have any questions please post it in [#219](https://github.com/thesupersonic16/HedgeModManager/issues/219).

### NOTE: Please use the Bottles guide first!

# Guide Using Bottles
The guide for using bottles can be found over here: [Running on Linux](https://github.com/thesupersonic16/HedgeModManager/wiki/Running-on-Linux) (Incomplete)


## Notes for 64bit games
If you are trying to mod a 64bit game (e.g., Sonic Frontiers), the game may not boot with the modloader installed. To work around this, you will manually need to put a `mscoree.dll` file into the same folder as your game's exe (which is the same folder that holds the `d3d11.dll` file -- This is the modloader).

If you run into this issue, you can grab a **64bit `mscoree.dll`** file from here:  https://www.dll-files.com/mscoree.dll.html -- Be sure to grab the 64bit version. Version `10.0.14393.0` is the one that has been tested.

If 64bit games continue to fail to boot with the modloader, you may need to start with a clean prefix for that game and install dotnet48 using Proton 5.0. You can do this by downloading Proton 5.0 from Steam (from Desktop Mode on Steam Deck) and then selecting Proton 5.0 as your Hedge Mod Manager Proton version from SteamTinkerLaunch. Then you can run Hedge Mod Manager.

Alternatively, there is a guide on how to do this using [Protontricks](https://github.com/thesupersonic16/HedgeModManager/issues/219#issuecomment-1363093591) on Steam Deck.


# Guide Using Bottles (OLD)

**NOTE: The guide below is outdated, while it may still work, you will need to enable home permissions within flatseal to allow games to be detected**
![Guide](https://github.com/RushingAlien/Bottle-configs/raw/main/hedgemodmangaer%20on%20linux%20guide.png?raw=true)

[The bottle config](https://github.com/RushingAlien/Bottle-configs/releases/download/First-release/Hedgemodbottle.yml)