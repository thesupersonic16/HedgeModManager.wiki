# Running on Linux

Hedge Mod Manager wasn't designed to run on Linux, due to using WPF and targeting Windows games. However, using the latest compile from [GitHub Actions](https://nightly.link/thesupersonic16/HedgeModManager/workflows/build/rewrite/HedgeModManager-Release.zip) alongside Wine or Proton (make sure to use wine/proton tricks with `dotnet48 d3dx9 vcrun2019 d3dcompiler_47`) will allow Hedge Mod Manager to run under Linux.

Once you've set up your mods, in the launch options for the game put this in:
- `WINEDLLOVERRIDES='d3d9.dll=n,b' %command%` (Sonic Generations, Sonic Lost World)
- `WINEDLLOVERRIDES='d3d11.dll=n,b' %command%` (Sonic Forces, Olympic Games Tokyo 2020, Puyo Puyo Tetris 2, Sonic Colors Ultimate, Sonic Origins)

Afterwards, your mods should be up and running.

**NOTES:**
- This assumes Steam is installed at `~/.steam` and that you have allowed HMM to access your `home` folder and all of the games (if not in the home folder).
- We recommend not putting HMM in a game folder, but instead somewhere else within your home folder like `~/HedgeModManager/`. This way, HMM will remember your last selected game. Giving HMM access to your home folder will also allow it to read your Steam configuration files so it can allow game switching within one instance.
- Sonic Generations mods that use `bb.ini`, `bb2.ini` and `bb3.ini` for file loading will currently not work under Linux.
- Due to how the Steam Deck is set up, you will have to use the Bottles method below for running HMM itself. Launch options for the games stay the same.

If you encounter any issues, please report it in [this issue](https://github.com/thesupersonic16/HedgeModManager/issues/219#issuecomment-1186411445).

# Guide Using Bottles (Linux, Steam Deck)

![Guide](https://github.com/RushingAlien/Bottle-configs/raw/main/hedgemodmangaer%20on%20linux%20guide.png?raw=true)

[The bottle config](https://github.com/RushingAlien/Bottle-configs/releases/download/First-release/Hedgemodbottle.yml)

**NOTE:**
- If you are using a Steam Deck, you must add a DWORD registry key to `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Avalon.Graphics` called `DisableHWAcceleration`, set to 1. Otherwise, HedgeModManager will crash on launch.