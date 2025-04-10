# FAQ (Frequently Asked Questions)

- [How does this thing work?](#how-does-this-thing-work)
- [Can we have `this data` or `that data?`](#can-we-have-this-data-or-that-data)
- [Why is not everything included in the C# Plugin?](#why-is-not-everything-included-in-the-c-plugin)
- [What is the deal with rounding?](#what-is-the-deal-with-rounding)
- [Why are the drivers' names not available?](#why-are-the-drivers-names-not-available)
- [Why is the CPU usage so high?](#why-is-the-cpu-usage-so-high)

## How does this thing work?

F1Telemetry Logger works in what seems like a complicated way, but once you understand it, it's pretty easy.

The workflow is as follows:

```mermaid
flowchart LR
 subgraph s1["F1Manager2024Telemetry.exe"]
        n1
        n2
        n3
        n4
  end
    n1 -- Starts --> n2
    n1 -- Starts (if enabled) --> n3
    n1 -- Starts (if enabled) --> n4
    n1 -- Starts --> n6
    n5 -- Upload settings --> n1 & n2 & n3 & n4
    n2 -- Sends to --> n3
    n2 -- Sends to --> n4
    n3 -- Exports to --> n10
    n6 --> n7
    n4 -- Sends to --> n12
    n12 -- Reads --> n8
    n8 --> n9
    n7 -- Reads Game's Memory --> n11
    n2 -- Reads --> n11

    n1@{ shape: subproc, label: "main.py"}
    n2@{ shape: subproc, label: "telemetry_server.py"}
    n3@{ shape: subproc, label: "telemetry_exporter.py"}
    n4@{ shape: subproc, label: "telemetry_plotter.py"}
    n6@{ shape: proc, label: "Cheat Engine"}
    n5@{ shape: rounded, label: "settings.ini"}
    n7@{ shape: subproc, label: "LogginTable.CT"}
    n8@{ shape: rounded, label: "F1Manager2024TelemetryPlugin.dll"}
    n9@{ shape: proc, label: "SimHub"}
    n10@{ shape: rounded, label: "CSV Files"}
    n11@{ shape: hexagon, label: "Shared Memory Data"}
    n12@{ shape: stadium, label: "UDP Server"}
```

## Can we have `this data` or `that data`?

Finding new data points inside the game is a long and tedious process. I have to manually scan the memory of the game, change the desired value, and look up if anything has changed in the memory. This makes certain data points that change spots in memory almost impossible to get. I am obviously always working on obtaining more, and when I do, I add them to the script.

If you have data points to request that I may have forgotten about, please feel free to do so, and I'll try to find them.

## Why is not everything included in the C# Plugin?

Yes, this would, in the end, make it way easier, but my current knowledge of C# prevents me from doing so. I'm still learning, and once I'm good enough, I'll be able to handle everything in the plugin!

## What is the deal with rounding?

SimHub's NCalc rounds values extensively, so it is preferable to use JavaScript to read values if you want the best precision.

## Why are the drivers' names not available?

I've yet to make a reliable connection between the driver ID and their name. I'm still working on it, and once it's ready, I'll add it.

## Why is the CPU usage so high?

Due to the manner of how the code is written and the flow of data, CPU usage is quite high currently, I'm working to reduce it as much as possible by avoiding infinite loops, but in the end the transition to an all C# Plugin will greatly reduce CPU usage.

Overall, if you can run F1 Manager 2024 at a comfortable framerate, you probably won't notice the performance difference.

For context my Ryzen 5 5600X is sucked for around 18% by the Python Scripts, 5% by Cheat Engine and 5% by SimHub