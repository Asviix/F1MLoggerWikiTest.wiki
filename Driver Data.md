- [Introduction](#introduction)
    - [How to access the data?](#how-to-access-the-data)
- [Position](#position)
- [Driver Number](#driver-number)
- [Pitstop Status](#pitstop-status)
- [Turn Number](#turn-number)
- [Current Lap](#current-lap)
- [Last S1 Time](#last-s1-time)
- [Last S2 Time](#last-s2-time)
- [Last S3 Time](#last-s3-time)
- [Speed](#speed)
- [RPM](#rpm)
- [Gear](#gear)
- [Charge](#charge)
- [Fuel](#fuel)
- [Tyres](#tyres)
  - [Temperature](#temperature)
  - [Wear](#wear)
- [Pace Mode](#pace-mode)
- [Fuel Mode](#fuel-mode)
- [ERS Mode](#ers-mode)
- [DRS Mode](#drs-mode)
- [Engine Temp](#engine-temp)
- [Engine Wear](#engine-wear)
- [Gearbox Wear](#gearbox-wear)
- [ERS Wear](#ers-wear)


# Introduction

Unlike the session data, the drivers' data is separated between all 22 drivers in a session, available here:
```
- Ferrari1
- Ferrari2
- McLaren1
- McLaren2
- RedBull1
- RedBull2
- Mercedes1
- Mercedes2
- Alpine1
- Alpine2
- Williams1
- Williams2
- Haas1
- Haas2
- RacingBulls1
- RacingBulls2
- KickSauber1
- KickSauber2
- AstonMartin1
- AstonMartin2
- MyTeam1 [Only available when playing My Team]
- MyTeam2 [Only available when playing My Team]
```

### How to access the data?

`return $prop('F1Manager.[CarName]_[DataPoint]')`; for example: `return $prop('F1Manager.MyTeam1_Position')` will return the position of the driver in the MyTeam1 car.

# Position

This data represents the position of the selected driver.

### Data Format

Integer

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_Position')`

# Driver Number

This data returns the current racing number of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_DriverNumber')` will return 31 if that driver is Esteban Ocon.

### Data Format

Integer

# Pitstop Status

This data returns the current Pitstop State of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_PitStopStatus')` will return In Garage if the driver is in the garage during a practice session.

### Data Format

String

#### Possible Values

- "None"
- "Requested"
- "Entering"
- "Queuing"
- "Stopped"
- "Exiting"
- "In Garage"
- "Jack Up"
- "Releasing"
- "Car Setup"
- "Pit Stop Approach"
- "Pit Stop Penalty"
- "Waiting for Release"

# Turn Number

This data returns the current turn number the driver is at.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_TurnNumber')`

### Data Format

Integer

# Current Lap

This data returns the current lap that driver is currently in.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_CurrentLap')`

### Data Format

Integer

# Current Lap Time

This data returns the current lap time of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_CurrentLapTime')`

### Data Format

Float  
`32.0780029296875` for 32 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('F1Manager.MyTeam1_CurrentLapTime'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.MyTeam1_CurrentLapTime'))` returns the time in SimHub's Timespan format.

# Driver Best Lap

This data returns the best lap time of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_DriverBestLap')`

### Data Format

Float  
`92.0780029296875` for 5 minutes, 24 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('F1Manager.MyTeam1_DriverBestLap'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.MyTeam1_DriverBestLap'))` returns the time in SimHub's Timespan format.

# Last S1 Time

This data returns the last Sector 1 Time of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_LastS1Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('F1Manager.MyTeam1_LastS1Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.MyTeam1_LastS1Time'))` returns the time in SimHub's Timespan format.

# Last S2 Time

This data returns the last Sector 2 Time of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_LastS2Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('F1Manager.MyTeam1_LastS2Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.MyTeam1_LastS2Time'))` returns the time in SimHub's Timespan format.

# Last S3 Time

This data returns the last Sector 3 Time of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_LastS3Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('F1Manager.MyTeam1_LastS3Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.MyTeam1_LastS3Time'))` returns the time in SimHub's Timespan format.

# Speed

This data returns the current speed in KPH of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_Speed')`

### Data Format

Integer

# RPM

This data returns the Engine's RPM of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_Rpm')`

### Data Format

Integer

# Gear

This data represents the current gear that driver is in.

### Accessing the Data

For example: `return $prop('F1Manager.RacingBulls1_Gear')`

### Data Format

Integer

# Charge

This data represents the percentage of charge of that driver's ERS battery.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_Charge')`

### Data Format

`0.81` this data is between 0 (0%) and 1 (100%) --> Float

### How to Format This Value

Multiply it by 100 to get the percentage.

# Fuel

This data represents the current Fuel Load in Kilograms of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_Fuel')`

### Data Format

Float

# Tyres

## Compound

This data represents the current tyre compound the driver has on his car.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_TyreCompound')`

### Data Format

String

### Possible Values

- "Soft"
- "Medium"
- "Hard"
- "Inter"
- "Wet"

## Temperature

This data represents the current Tyre Temperature of driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_flTemp')`

You can change `fl` to `fr` `rl` or `rr` to access all 4 Tyres.

### Data Format

Float

## Wear

This data represents the current Tyre Wear of that driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_flDeg')`

You can change `fl` to `fr` `rl` or `rr` to access all 4 Tyres.

### Data Format

Float

# Pace Mode

This data represents the current pace mode of the driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_PaceMode')`

### Data Format

String

### Possible Values

- "Conserve"
- "Light"
- "Standard"
- "Aggressive"
- "Attack"

# Fuel Mode

This data represents the current fuel mode of the driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_FuelMode')`

### Data Format

String

### Possible Values

- "Conserve"
- "Balanced"
- "Push"

# ERS Mode

This data represents the current ERS mode of the driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_ERSMode')`

### Data Format

String

### Possible Values

- "Neutral"
- "Harvest"
- "Deploy"
- "Top Up"

# DRS Mode

This data represents the current DRS mode of the driver.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_DRSMode')`

### Data Format

String

### Possible Values

- "Disabled"
- "Detected"
- "Enabled"
- "Active"

# Engine Temp

This data represents the current engine temperature of the driver's car.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_EngineTemp')`

### Data Format

Float

# Engine Wear

This data represents the current wear percentage of the engine.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_EngineDeg')`

### Data Format

Float

# Gearbox Wear

This data represents the current wear percentage of the gearbox.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_GearboxDeg')`

### Data Format

Float

# ERS Wear

This data represents the current wear percentage of the ERS system.

### Accessing the Data

For example: `return $prop('F1Manager.MyTeam1_ERSDeg')`

### Data Format

Float