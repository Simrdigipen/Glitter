# Glitter

A Windows bomb-placing game written in C++. Place bombs strategically to blow up obstacles and defeat all the thieves.

**[Download the latest release](../../releases/latest)** (Windows 64-bit)

## How to play

1. Download `Glitter.zip` and extract all files.
2. Open the `Glitter` folder and run `Glitter.exe`.

If `MSVCP140.dll`, `VCRUNTIME140.dll` or `VCRUNTIME140_1.dll` is reported missing, install the [Visual C++ Redistributable (x64)](https://aka.ms/vc14/vc_redist.x64.exe).

## Controls

- **Move:** WASD
- **Place bomb:** Space
- **Place wall:** E
- **Level editor:** left click to place, right click to erase, 1-5 to change brush

## Features

- Normal and Turf War modes
- Tutorial
- Bombs, breakable walls and power-ups
- Basic in-game level editor

## My contribution

Gameplay Programmer in a team of 4, 2026 Trimester 2. Over 10 weeks of development, I owned the mesh drawer, sprite renderer, HUD, tile mapping, collision, level loading and level editor.

- **Trade-off:** As in my previous project, the level editor has no hot-reloading. Saving updates the selected level, and exiting without saving discards the changes.
- **What failed:** I did not complete hot-reloading (reloading changes while the game runs) for the level editor.
- **What shipped:** A fully playable game with 32 × 18 tile-based levels and a basic level editor.

## Built with

C++, Alpha Engine, FMOD (audio), FreeType (fonts) and Visual Studio.

## Team and credits

Student team project for CSD1451, 2026 Trimester 2.

- **Xavier:** characters, UI and Turf War
- **Zijie:** AI and sound
- **Isaac:** power-ups and bombs

All content © 2026 DigiPen Institute of Technology Singapore. All Rights Reserved
