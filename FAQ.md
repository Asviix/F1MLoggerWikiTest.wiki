# FAQ (Frequently Asked Questions)

- [How does this thing work?](#how-does-this-thing-work)
- [Can we have `this data` or `that data?`](#can-we-have-this-data-or-that-data)
- [Why are the drivers' names not available?](#why-are-the-drivers-names-not-available)
<<<<<<< HEAD
- [The CT file is shown as a virus.](#the-ct-file-is-shown-as-a-virus)
=======
>>>>>>> d9f426224c4a4d12bb6bbfbf2e08a32d18a49e63

## How does this thing work?

The workflow is as follows:

```mermaid
flowchart LR
 subgraph s1["SimHub"]
        n3
  end
    n1 -- Starts --> n2
    n2 -- Writes to --> n5
    n3 -- Reads --> n5

    n1@{ shape: proc, label: "Cheat Engine"}
    n2@{ shape: subproc, label: "LogginTable.CT"}
    n3@{ shape: rounded, label: "F1Manager2024Plugin.dll"}
    n5@{ shape: hexagon, label: "Shared Memory Data"}
```

## The CT file is shown as a virus.

This is common for Cheat Engine Tables, since the program reads memory, Windows sees it as a thread.

The file is obviously completely safe, you can see the code yourself in the CT file or in the GitHub.

- [Virus Total Analysis](https://www.virustotal.com/gui/file/4f3ce7b0ac0945d1a3f193a6ee03d7490d199516c150f3d263fb663b0ec6fd40/detection)

## Can we have `this data` or `that data`?

Finding new data points inside the game is a long and tedious process. I have to manually scan the memory of the game, change the desired value, and look up if anything has changed in the memory. This makes certain data points that change spots in memory almost impossible to get. I am obviously always working on obtaining more, and when I do, I add them to the script.

If you have data points to request that I may have forgotten about, please feel free to do so, and I'll try to find them.

## Why are the drivers' names not available?

I've yet to make a reliable connection between the driver ID and their name. I'm still working on it, and once it's ready, I'll add it.