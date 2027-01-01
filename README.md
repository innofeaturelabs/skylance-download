# Skylance for Windows

**Skylance** is a free 3D fighter jet game by [InnoFeature Labs](https://innofeaturelabs.com/games/skylance/). Take off from your home airbase, fly 15 aircraft over mountains, coast and ocean, land on runways and an aircraft carrier, and fly 18 missions. Free, with no ads.

You can also [play it in your browser](https://innofeaturelabs.com/games/skylance/) with nothing to install.

![Skylance fighter jet flying over mountains at sunset](screenshots/hero-mountains-1280.jpg)

| | |
|---|---|
| ![Fighter jet flying along the coastline above the ocean](screenshots/coast-and-sea-1280.jpg) | ![Combat mode with the HUD locked on an enemy fighter](screenshots/dogfight-1280.jpg) |
| ![Flying low over farmland towards the home airbase](screenshots/valley-low-pass-1280.jpg) | |

## Download

Get **Skylance-Setup.exe** from the [latest release](../../releases/latest).

SHA-256 of `Skylance-Setup.exe` (version 1.0.0):

```
8b4e6134c6a35378f4c53849814b37a01caf6ca0f8207d85577998494a806450
```

To check your download, open PowerShell in your Downloads folder and run:

```
Get-FileHash .\Skylance-Setup.exe -Algorithm SHA256
```

The hash it prints must match the one above.

## System requirements

- Windows 10 or Windows 11, 64-bit
- About 300 MB of free disk space
- A keyboard, or a game controller (Xbox-style controllers work)
- Any graphics card that runs recent 3D games or Chrome well. If the game feels slow, pick a lower graphics level in Settings.

No internet connection is needed to play.

## Install

1. Download `Skylance-Setup.exe` from the [latest release](../../releases/latest).
2. Double-click it.
3. The installer is new and not yet code-signed, so Windows may show **"Windows protected your PC"** with **Publisher: Unknown publisher**. Choose **More info**, then **Run anyway**. Your browser may also ask you to confirm the download first.
4. Follow the installer. Skylance then opens from the Start menu or the desktop shortcut.

To remove it, use **Settings > Apps > Installed apps > Skylance > Uninstall**.

## How to play

- **W** / **S**: faster / slower (hold W for the afterburner)
- **Arrow keys**: climb, descend and bank
- **G**: landing gear, **C**: camera, **M**: map, **B**: way to the nearest base
- In Combat: **Space** cannon, **F** missile, **X** flares
- **F11**: switch full screen

The full guide is on the [Skylance page](https://innofeaturelabs.com/games/skylance/). Every key can be changed in Settings.

## Credits

- Game: made by InnoFeature Labs. Terrain, aircraft, buildings, clouds, water and all sounds are made in code for Skylance.
- 3D engine: [three.js](https://threejs.org) (MIT licence).
- Textures: [ambientCG](https://ambientcg.com) (CC0): Rock063, Grass004, Ground020, Snow015, Asphalt031.
- People: the Swat Guy character and animations from [Mixamo](https://www.mixamo.com) (Adobe), used under Mixamo's licence.
- Font: [Rajdhani](https://fonts.google.com/specimen/Rajdhani) by Indian Type Foundry (SIL Open Font Licence 1.1).
- Noise: 2D simplex noise by Ashima Arts and Stefan Gustavson (MIT licence).
- Desktop app: [Electron](https://www.electronjs.org) (MIT licence).

The full licence texts are included with the game.

## About this repository

This repository only hosts the Windows download. The game's code is not here.

© 2027 InnoFeature Labs. All rights reserved.
