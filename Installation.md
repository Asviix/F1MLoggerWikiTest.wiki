## Contents
1. [Cheat Engine](#cheat-engine)
2. [SimHub](#simhub)
3. [Starting Everything](#starting-everything)

## Cheat Engine

##### What is Cheat Engine?

Cheat Engine is an open-source memory scanner and debugger primarily used for modifying single-player games running on Windows. It allows users to scan the memory of a running process to locate specific values, such as health, ammo, or currency, and modify them in real-time. This is achieved by searching for memory addresses that store these values and altering them directly.

Cheat Engine is also equipped with a variety of tools, including:
- **Memory Scanner**: Used to find variables within a game's memory.
- **Debugger**: Allows users to analyze and manipulate the behavior of a program.
- **Assembler/Disassembler**: Enables users to view and edit assembly code.
- **Speedhack**: Adjusts the speed of a game.
- **Trainer Maker**: Facilitates the creation of standalone cheat applications.

While Cheat Engine is a powerful tool for game modification, it is also used for educational purposes, such as learning about memory management and debugging in software development. However, it is important to note that its use in multiplayer games is generally prohibited and can result in bans or other penalties.

For this project, Cheat Engine is used to read specific memory locations in F1 Manager 2024 to extract data, which is then processed and shared with SimHub for visualization.

##### Installing Cheat Engine
- Go to https://www.cheatengine.org/ and download the latest release.
  - This is the only legitimate link to download Cheat Engine from, be careful of false links!
<p align="center">
    <img src="https://i.imgur.com/zN3KqYj.png">
</p>

- Run `CheatEngine76.exe` (or whatever the release version is.)
  - Windows might flag the installer as a virus. I can assure you, Cheat Engine is completely safe to install and use. The problem is that as the program is designed to read memory, which could be used for malicious intents, Windows flags it as a Malware.
- Follow the Installation process.
- Cheat Engine is now ready to use.

##### Installing the Logging Table
---

##### What is a `.CT` file?
A `.CT` file is a file extension used by Cheat Engine, which is a predifined table with a Process to target (in this case F1Manager24.exe).
The `.CT` file also contains the LUA code, which handles the exporting to the Shared Memory File.
The source code of the `.CT` file is available in the repo in `src/Code.lua`.

##### Installation
- Download `LoggingTable.CT`
  - As always, Windows might flag it as a virus, so take that into account.
- Drop the file anywhere you'd like.
  - Preferably not in your `C:` drive, as SimHub might not have the permission to read there.

## SimHub
If you're here, I assume you already know what SimHub is and how to use it, if not, check tutorials online.

##### Installing the plugin
Installing plugins in SimHub is really straightforward; Just drop the `.dll` file from the latest release in the root directory of SimHub (usually `C:\ProgramFiles\SimHub`)

##### Setting up the plugin
When starting SimHub with the plugin for the first time, you will be prompted to enable the plugin. Make sure you enable both options as shown in the screenshot below.
<img src="https://i.imgur.com/EHLeFf3.png">

##### Settings
You shoud now be able to spot in the left-hand side of the SimHub window the panel for the plugin's settings.
<p align="center">
    <img src="https://i.imgur.com/QdVa03Y.png">
</p>

In these settings, you'll find multiple settings, which are explained in [[Setup]].

## Starting Everything

- Make sure the game is running
- Start `LoggingTable.CT`
- Start SimHub
- Create a Dashboard or access the data how you'd like.
