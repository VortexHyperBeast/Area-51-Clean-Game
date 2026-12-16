# Area 51 (2005) – Clean Install

A clean, unmodified install of *Area-51* (2005) for modern Windows PCs, built from the Dreamland-51 source port. Download two files, extract them into one folder and play. No mods, no extra game modes, nothing added on top of the original game.

**[Download from Releases](https://github.com/VortexHyperBeast/Area-51-Clean-Game/releases/tag/AREA-51)**

# Installation

1. Go to the [Releases page](https://github.com/VortexHyperBeast/Area-51-Clean-Game/releases/tag/AREA-51) and download both files:
   * `Dreamlnd51-Assets-RC1.zip` (game data)
   * `A51-windows-x64-release.zip` (game executable)
2. Create a new, empty folder for the game, for example `C:\Games\Area51`.
3. Extract `Dreamlnd51-Assets-RC1.zip` into that folder.
4. Extract `A51-windows-x64-release.zip` into the same folder. Allow it to merge folders so that `A51.exe` and its `SHADERS` folder sit next to the game data.
5. Run `A51.exe`.

Keep the `SHADERS` folder that came with the executable. The game checks that its shaders match the executable and will not start with shaders from a different build.

To uninstall, delete the game folder.

# Table of Contents

1. [Installation](#installation)
2. [What You Get](#what-you-get)
3. [Requirements](#requirements)
4. [Playing](#playing)
5. [Troubleshooting](#troubleshooting)
6. [Building From Source](#building-from-source)
7. [Credits](#credits)

# What You Get

* The original *Area-51* campaign, multiplayer, interface and gameplay.
* A 64-bit executable that runs on current versions of Windows.
* Direct3D 12 / Vulkan rendering, keyboard, mouse and gamepad support, and high frame rate support from the Dreamland-51 port.
* No mods or gameplay changes.

# Requirements

* Windows 10 or 11, 64-bit.
* A graphics card with Direct3D 12 or Vulkan support.
* A few GB of free disk space (the asset pack alone is a 1.5 GB download).

# Playing

* Settings for video, audio and controls are in the in-game options menu.
* Gamepads are detected automatically.
* Multiplayer: hosts are joined directly by IP from the `select server` dialog. LAN games work as is; internet hosts may need to forward the game's port on their router.

# Troubleshooting

* **The game does not start or closes right away.** Make sure `A51.exe`, the `SHADERS` folder and the extracted game data are all in the same folder, and that the two zips came from the same release.
* **Black screen on start-up.** Some settings can cause a black prewarm screen. Delete `Config.ini` in the game's data folder to reset settings, then start again.
* **Windows SmartScreen warning.** The executable is not code-signed. Choose *More info*, then *Run anyway*.

# Building From Source

Most players only need the release download above. To compile the executable yourself, you need Visual Studio 2022 with the C++ desktop tools, CMake and Python. From a Visual Studio developer terminal in the repository root:

```powershell
cmake -DA51_PRESET=windows-msvc-x64 -DA51_CONFIG=Release -P cmake/BuildGame.cmake
```

The executable is written to `build/windows-msvc-x64/Apps/GameApp/Release/A51.exe`, and its shaders to `build/shaders/GameApp/release`. Copy both into a game folder that holds the asset pack, as in [Installation](#installation).

# Credits

This repository is a clean copy of **Dreamland-51**, the *Area-51* source port by [Source2Spy](https://github.com/Source2Spy/area51-pc) and its contributors. All engine, renderer and platform work comes from that project. Project discussion: [Dreamland-51 Discord](https://discord.gg/7gGhFSjxsq).

*Area-51* was developed by **Inevitable Entertainment** and published by **Midway Games**.

## A Short History of Area-51

*Area-51* was released on April 25, 2005, for PC, PlayStation 2 and the original Xbox. It was developed by Inevitable Entertainment and published by Midway Games. The PC version was later distributed as freeware with United States Air Force sponsorship. Official support eventually ended.

The source used by this project comes from a development snapshot dated March 31, 2005, at 10:40:19, shortly before the game's commercial release. According to the history accompanying the original source release, the files were discovered at a garage sale involving a former THQ developer.

That snapshot contains the Entropy engine, game code and targets for PC, PlayStation 2 and Xbox, as well as early GameCube work and debug symbols for several platforms. The source snapshot does not contain the complete retail game assets.

## Community Tools

<details>
<summary>Show community tools</summary>

| Project | Description |
| --- | --- |
| [Engine-51](https://github.com/bigianb/engine-51) | Area-51 asset viewer |
| [Json-Playsurface-Processer](https://github.com/gabengaGamer/json-playsurface-processer) | Imports `.playsurface` maps into Blender |
| [DAT-Tool](https://github.com/gabengaGamer/DAT-Tool) | Command-line tools for Tribes: Aerial Assault DAT archives |

</details>

# License

This repository contains source code originating from an unofficial release of *Area-51* (2005), developed by Inevitable Entertainment and published by Midway Games. The original game code, assets, name and trademarks remain the property of their respective rights holders, including Warner Bros. Discovery.

Dreamland-51 is an independent, non-commercial community project. The repository is maintained in good faith for preservation and development work and is not an official release from the original developers or publishers. Making the source available here does not grant a license to the original game or its assets.

Warner Bros. Discovery, Skydance Corporation, Midway Games and Inevitable Entertainment are not affiliated with, do not endorse and are not involved in the project.

Third-party components have their own licenses, including Unlicense, BSD, MIT and LGPLv3 terms where applicable. See `legalnotices.txt`, `thirdpartylegalnotices.txt`, `fontlegalnotices.txt` and the license files distributed with individual libraries.
