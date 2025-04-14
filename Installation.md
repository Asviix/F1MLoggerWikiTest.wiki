## Contents
1. [Cheat Engine](#cheat-engine)
2. [SimHub](#simhub)
3. [Starting Everything](#starting-everything)

## Cheat Engine

##### What is Cheat Engine?

I use Cheat Engine to read the data at specific memory spots to extract the data I need.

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

<<<<<<< HEAD
## SimHub
If you're here, I assume you already know what SimHub is and how to use it, if not, check tutorials online.
=======
![image](https://github.com/user-attachments/assets/c3288199-7130-47f8-864a-257d71f2708a)
>>>>>>> c2c2728f31cae74c88a780df9ca606ee9bfa07df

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
<<<<<<< HEAD
- Create a Dashboard or access the data how you'd like.
=======
- If prompted, enable the Plugin and the Left Side-bar Menu
- Go to the Plugin's settings in the Left Side-bar.
- A menu like this should appear:
![image](https://github.com/user-attachments/assets/2225bd54-7947-4fec-b175-77de9dfeaa31)
- The details of what each settings does is detailled in [[Settings]]
- Make sure you set the `Path` setting to the `F1Manager_Telemetry` file that Cheat Engine created in the same folder folder as where `LoggingTable.CT` is located.
- The plugin is now correctly configured!

## Accessing the data in an overlay

- You need to use SimHub Dash Studio to display the data.
- You can use [This excellent tutorial](https://www.youtube.com/watch?v=oMfM26bKSfs&list=PLj6IWctON6wbdZOrq6pEc9YtEKVG5R3iz) to learn how to use it.
- The list of data you can access from the is detailled in [[Session Data]] and [[Driver Data]].

## You're done!

If you have any more questions, feel free to ask me on `asviix` in discord or in the overtake.gg forums, I'll make sure to answer your questions asap!
>>>>>>> c2c2728f31cae74c88a780df9ca606ee9bfa07df
