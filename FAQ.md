# FAQ (Frequently Asked Questions)

## Table of Contents
- [How does this plugin work?](#how-does-this-plugin-work)
- [Can this work for F1 Manager 2022/2023?](#can-this-work-for-f1-manager-20222023)
- [Can we have additional data points?](#can-we-have-additional-data-points)
- [Why are the drivers' names not available?](#why-are-the-drivers-names-not-available)
- [The CT file is flagged as a virus.](#the-ct-file-is-flagged-as-a-virus)
- [Why use Cheat Engine?](#why-use-cheat-engine)

---

### How does this plugin work?

The workflow is as follows:

```mermaid
flowchart LR
    subgraph SimHub
        Plugin
    end
    CheatEngine -- Starts --> LoggingTable
    LoggingTable -- Writes to --> SharedMemory
    Plugin -- Reads --> SharedMemory
```

Basically, I use Cheat Engine to read memory from the game, the data is then parsed as JSON and sent into a Shared Memory File, that file is read by the plugin to display that data in SimHub!

### Can this work for F1 Manager 2022/2023?

I honestly have no idea. I have not yet tried, I want to finish building the plugin for F1 Manager 2024 first, then focus on making it compatible with the other titles.

### The CT file is flagged as a virus.

This is common for Cheat Engine Tables, since the program reads memory, Windows sees it as a threat.

The file is obviously completely safe, you can see the code yourself in the CT file or in the GitHub.

- [Virus Total Analysis](https://www.virustotal.com/gui/file/4f3ce7b0ac0945d1a3f193a6ee03d7490d199516c150f3d263fb663b0ec6fd40/detection)

### Can we have additional data points?

Finding new data points inside the game is a long and tedious process. I have to manually scan the memory of the game, change the desired value, and look up if anything has changed in the memory. This makes certain data points that change spots in memory almost impossible to get. I am obviously always working on obtaining more, and when I do, I add them to the script.

If you have data points to request that I may have forgotten about, please feel free to do so, and I'll try to find them.

### Why are the drivers' names not available?

I've yet to make a reliable connection between the driver ID and their name. I'm still working on it, and once it's ready, I'll add it.

### Why use Cheat Engine?

Reading Memory is tough in C#, especially since SimHub's Plugins run in 32-Bit and F1 Manager 2024 is a 64-Bit process, so reading memory from it is especially hard.

In the end and if I manage it, I could read the memory directly from the C# Plugin.