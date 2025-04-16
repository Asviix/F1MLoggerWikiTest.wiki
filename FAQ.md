# FAQ (Frequently Asked Questions)

## Table of Contents
- [FAQ (Frequently Asked Questions)](#faq-frequently-asked-questions)
  - [Table of Contents](#table-of-contents)
    - [How does this plugin work?](#how-does-this-plugin-work)
    - [What is a Shared Memory File (MMF)?](#what-is-a-shared-memory-file-mmf)
      - [How it works](#how-it-works)
      - [Why use a Shared Memory File?](#why-use-a-shared-memory-file)
    - [Can this work for F1 Manager 2022/2023?](#can-this-work-for-f1-manager-20222023)
    - [The CT file is flagged as a virus.](#the-ct-file-is-flagged-as-a-virus)
    - [Can we have additional data points?](#can-we-have-additional-data-points)
    - [Why are the drivers' names not available?](#why-are-the-drivers-names-not-available)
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

### What is a Shared Memory File (MMF)?

A Shared Memory File (MMF) is a mechanism that allows multiple processes to access the same block of memory, enabling efficient data sharing between them. In the context of this plugin, the MMF acts as a bridge between Cheat Engine and the SimHub plugin.

#### How it works
1. **Cheat Engine**: Reads memory from the F1 Manager 2024 game process and extracts relevant data points such as car telemetry, session information, and weather conditions.
2. **Shared Memory File**: Cheat Engine writes this data into the MMF at a high frequency (e.g., 100Hz). The MMF is essentially a binary file that resides in memory and can be accessed by other processes.
3. **SimHub Plugin**: The plugin reads the data from the MMF and parses it into a format that SimHub can use to display dashboards, charts, and other telemetry visualizations.

#### Why use a Shared Memory File?
- **Performance**: MMFs are highly efficient for inter-process communication (IPC) because they avoid the overhead of traditional file I/O or network communication.
- **Real-Time Updates**: The MMF allows data to be updated and accessed in real-time, which is critical for telemetry applications where latency can impact the user experience.
- **Compatibility**: Since Cheat Engine and the SimHub plugin operate in different environments (32-bit vs. 64-bit), the MMF provides a neutral ground for data exchange without requiring direct memory access between the two.
- **Simplicity**: Using an MMF simplifies the architecture by decoupling the data producer (Cheat Engine) from the consumer (SimHub plugin). This modular approach makes the system easier to maintain and extend.

By leveraging a Shared Memory File, the plugin ensures smooth and efficient communication between the game and SimHub, enabling users to access detailed telemetry data in real-time.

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