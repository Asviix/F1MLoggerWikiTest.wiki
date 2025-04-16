# Installation

## Video Tutorial
I have created a [Video Tutorial](https://www.youtube.com/watch?v=ZPIik5NigZc) to explain the basics of how to install and configure the plugin.

---

## Cheat Engine

### What is Cheat Engine?

Cheat Engine is an open-source memory scanner and debugger primarily used for modifying single-player games running on Windows. It allows users to scan the memory of a running process to locate specific values, such as health, ammo, or currency, and modify them in real-time.

For this project, Cheat Engine is used to read specific memory locations in F1 Manager 2024 to extract data, which is then processed and shared with SimHub for visualization.

### Installing Cheat Engine
1. Go to [https://www.cheatengine.org/](https://www.cheatengine.org/) and download the latest release.
   - Be cautious of false links; this is the only legitimate source.
2. Run the installer (e.g., `CheatEngine76.exe`).
   - Windows might flag the installer as a virus. This is a false positive due to the program's ability to read memory.
3. Follow the installation process.
4. Cheat Engine is now ready to use.

### Installing the Logging Table

#### What is a `.CT` file?
A `.CT` file is a predefined table used by Cheat Engine to target a specific process (in this case, `F1Manager24.exe`). It also contains LUA code to handle exporting data to the shared memory file.

#### Installation
1. Download the `LoggingTable.CT` file.
   - Windows might flag it as a virus; this is a false positive.
2. Place the file in a directory of your choice.
   - Avoid placing it in the `C:` drive, as SimHub might not have the necessary permissions to read from there.

---

## SimHub

### Installing the Plugin
1. Download the `.dll` file from the latest release.
2. Place the `.dll` file in the root directory of SimHub (usually `C:\Program Files\SimHub`).

### Setting up the Plugin
1. Start SimHub. When prompted, enable the plugin.
2. Ensure both options are enabled as shown in the screenshot below:
   <img src="https://i.imgur.com/EHLeFf3.png">

### Configuring the Plugin
1. Locate the plugin's settings panel on the left-hand side of the SimHub window:
   <p align="center">
       <img src="https://i.imgur.com/QdVa03Y.png">
   </p>
2. Adjust the settings to your preferences.

---

## Starting Everything
1. Start F1 Manager 2024.
2. Run the `LoggingTable.CT` file in Cheat Engine.
3. Start SimHub.
4. Create a dashboard or access the data as desired.
