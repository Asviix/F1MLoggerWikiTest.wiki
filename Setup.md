## Contents
1. [Memory Mapped File Configuration](#memory-mapped-file-configuration)
2. [Exporter Configuration](#exporter-configuration)
3. [Tracked Drivers](#tracked-drivers)


## Settings

The plugin has a number of settings, some of which are optional, to make sure the Plugin runs as intended.
<p align="center">
    <img src="https://i.imgur.com/qh3Bzwb.png">
</p>

## Memory Mapped File Configuration

###### Select memory mapped file

- This setting is **REQUIRED**
- This is where you set the path to the Shared Memory File, created by Cheat Engine.
  - Make sure you select the `F1Manager_Telemetry` file, **NOT THE `.CT` file**
  - This file should be located where the `.CT` file is located.

## Exporter Configuration

###### Exporter Enabled

- This setting is **OPTIONAL**
- This selects whether the data is logged to CSV files, more information can be found in [[How it Works]]

###### Exporter Path

- This setting is **REQUIRED IF YOU HAVE THE EXPORTER ENABLED**
- This setting sets the path in which the CSV files will be exported to.

## Tracked Drivers

###### Select drivers to track

- This setting is **REQUIRED IF YOU HAVE THE EXPORTER ENABLED**
- This setting sets the drivers you want to track in the CSV files.
  - **THIS SETTING ONLY CONTROLS THE CSV FILES, NOT THE DATA AVAILABLE IN SIMHUB**
- **Warning:** Having a lot of drivers selected can come at the cost of Disk Space, make sure you have enough space left where you want to save the CSV files.
- Make sure you `Save Selection` after selecting drivers you want to track.

###### Selected Drivers
- This just shows which drivers will be exported to CSV files if the Exporter is enabled.