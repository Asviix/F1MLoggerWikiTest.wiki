<<<<<<< HEAD
- [Introduction](#introduction)
    - [How to access the data?](#how-to-access-the-data)
- [Position](#position)
    - [Data Format](#data-format)
    - [Accessing the Data](#accessing-the-data)
- [Driver Number](#driver-number)
    - [Accessing the Data](#accessing-the-data-1)
    - [Data Format](#data-format-1)
- [Pitstop Status](#pitstop-status)
    - [Accessing the Data](#accessing-the-data-2)
    - [Data Format](#data-format-2)
      - [Possible Values](#possible-values)
- [Turn Number](#turn-number)
    - [Accessing the Data](#accessing-the-data-3)
    - [Data Format](#data-format-3)
- [Current Lap](#current-lap)
    - [Accessing the Data](#accessing-the-data-4)
    - [Data Format](#data-format-4)
- [Current Lap Time](#current-lap-time)
    - [Accessing the Data](#accessing-the-data-5)
    - [Data Format](#data-format-5)
    - [How to format](#how-to-format)
      - [Example](#example)
- [Driver Best Lap](#driver-best-lap)
    - [Accessing the Data](#accessing-the-data-6)
    - [Data Format](#data-format-6)
    - [How to format](#how-to-format-1)
      - [Example](#example-1)
- [Last S1 Time](#last-s1-time)
    - [Accessing the Data](#accessing-the-data-7)
    - [Data Format](#data-format-7)
    - [How to format](#how-to-format-2)
      - [Example](#example-2)
- [Last S2 Time](#last-s2-time)
    - [Accessing the Data](#accessing-the-data-8)
    - [Data Format](#data-format-8)
    - [How to format](#how-to-format-3)
      - [Example](#example-3)
- [Last S3 Time](#last-s3-time)
    - [Accessing the Data](#accessing-the-data-9)
    - [Data Format](#data-format-9)
    - [How to format](#how-to-format-4)
      - [Example](#example-4)
- [Speed](#speed)
    - [Accessing the Data](#accessing-the-data-10)
    - [Data Format](#data-format-10)
- [RPM](#rpm)
    - [Accessing the Data](#accessing-the-data-11)
    - [Data Format](#data-format-11)
- [Gear](#gear)
    - [Accessing the Data](#accessing-the-data-12)
    - [Data Format](#data-format-12)
- [Charge](#charge)
    - [Accessing the Data](#accessing-the-data-13)
    - [Data Format](#data-format-13)
    - [How to Format This Value](#how-to-format-this-value)
- [Fuel](#fuel)
    - [Accessing the Data](#accessing-the-data-14)
    - [Data Format](#data-format-14)
- [Tyres](#tyres)
  - [Compound](#compound)
    - [Accessing the Data](#accessing-the-data-15)
    - [Data Format](#data-format-15)
    - [Possible Values](#possible-values-1)
  - [Temperature](#temperature)
    - [Accessing the Data](#accessing-the-data-16)
    - [Data Format](#data-format-16)
  - [Wear](#wear)
    - [Accessing the Data](#accessing-the-data-17)
    - [Data Format](#data-format-17)
- [Pace Mode](#pace-mode)
    - [Accessing the Data](#accessing-the-data-18)
    - [Data Format](#data-format-18)
    - [Possible Values](#possible-values-2)
- [Fuel Mode](#fuel-mode)
    - [Accessing the Data](#accessing-the-data-19)
    - [Data Format](#data-format-19)
    - [Possible Values](#possible-values-3)
- [ERS Mode](#ers-mode)
    - [Accessing the Data](#accessing-the-data-20)
    - [Data Format](#data-format-20)
    - [Possible Values](#possible-values-4)
- [DRS Mode](#drs-mode)
    - [Accessing the Data](#accessing-the-data-21)
    - [Data Format](#data-format-21)
    - [Possible Values](#possible-values-5)
- [Engine Temp](#engine-temp)
    - [Accessing the Data](#accessing-the-data-22)
    - [Data Format](#data-format-22)
- [Engine Wear](#engine-wear)
    - [Accessing the Data](#accessing-the-data-23)
    - [Data Format](#data-format-23)
- [Gearbox Wear](#gearbox-wear)
    - [Accessing the Data](#accessing-the-data-24)
    - [Data Format](#data-format-24)
- [ERS Wear](#ers-wear)
    - [Accessing the Data](#accessing-the-data-25)
    - [Data Format](#data-format-25)


=======
>>>>>>> f76ef7940d830e258fdd2c0f356c997284eb76bf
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

`return $prop('TelemetryPlugin.[CarName]_[DataPoint]')`; for example: `return $prop('TelemetryPlugin.MyTeam1_Position')` will return the position of the driver in the MyTeam1 car.

# Position

This data represents the position of the selected driver.

### Data Format

Integer

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_Position')`

# Driver Number

This data returns the current racing number of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_DriverNumber')` will return 31 if that driver is Esteban Ocon.

### Data Format

Integer

# Pitstop Status

This data returns the current Pitstop State of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_PitStopStatus')` will return In Garage if the driver is in the garage during a practice session.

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

For example: `return $prop('TelemetryPlugin.MyTeam1_TurnNumber')`

### Data Format

Integer

# Current Lap

This data returns the current lap that driver is currently in.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_CurrentLap')`

### Data Format

Integer

# Current Lap Time

This data returns the current lap time of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_CurrentLapTime')`

### Data Format

Float  
`32.0780029296875` for 32 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('TelemetryPlugin.MyTeam1_CurrentLapTime'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.MyTeam1_CurrentLapTime'))` returns the time in SimHub's Timespan format.

# Driver Best Lap

This data returns the best lap time of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_DriverBestLap')`

### Data Format

Float  
`92.0780029296875` for 5 minutes, 24 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('TelemetryPlugin.MyTeam1_DriverBestLap'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.MyTeam1_DriverBestLap'))` returns the time in SimHub's Timespan format.

# Last S1 Time

This data returns the last Sector 1 Time of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_LastS1Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('TelemetryPlugin.MyTeam1_LastS1Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.MyTeam1_LastS1Time'))` returns the time in SimHub's Timespan format.

# Last S2 Time

This data returns the last Sector 2 Time of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_LastS2Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('TelemetryPlugin.MyTeam1_LastS2Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.MyTeam1_LastS2Time'))` returns the time in SimHub's Timespan format.

# Last S3 Time

This data returns the last Sector 3 Time of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_LastS3Time')`

### Data Format

Float  
`32.0780029296875` for 34 seconds, and decimals.

### How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example

`return formatRaceTime($prop('TelemetryPlugin.MyTeam1_LastS3Time'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.MyTeam1_LastS3Time'))` returns the time in SimHub's Timespan format.

# Speed

This data returns the current speed in KPH of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_Speed')`

### Data Format

Integer

# RPM

This data returns the Engine's RPM of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_Rpm')`

### Data Format

Integer

# Gear

This data represents the current gear that driver is in.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.RacingBulls1_Gear')`

### Data Format

Integer

# Charge

This data represents the percentage of charge of that driver's ERS battery.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_Charge')`

### Data Format

`0.81` this data is between 0 (0%) and 1 (100%) --> Float

### How to Format This Value

Multiply it by 100 to get the percentage.

# Fuel

This data represents the current Fuel Load in Kilograms of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_Fuel')`

### Data Format

Float

# Tyres

## Compound

This data represents the current tyre compound the driver has on his car.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_TyreCompound')`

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

For example: `return $prop('TelemetryPlugin.MyTeam1_flTemp')`

You can change `fl` to `fr` `rl` or `rr` to access all 4 Tyres.

### Data Format

Float

## Wear

This data represents the current Tyre Wear of that driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_flDeg')`

You can change `fl` to `fr` `rl` or `rr` to access all 4 Tyres.

### Data Format

Float

# Pace Mode

This data represents the current pace mode of the driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_PaceMode')`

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

For example: `return $prop('TelemetryPlugin.MyTeam1_FuelMode')`

### Data Format

String

### Possible Values

- "Conserve"
- "Balanced"
- "Push"

# ERS Mode

This data represents the current ERS mode of the driver.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_ERSMode')`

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

For example: `return $prop('TelemetryPlugin.MyTeam1_DRSMode')`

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

For example: `return $prop('TelemetryPlugin.MyTeam1_EngineTemp')`

### Data Format

Float

# Engine Wear

This data represents the current wear percentage of the engine.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_EngineDeg')`

### Data Format

Float

# Gearbox Wear

This data represents the current wear percentage of the gearbox.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_GearboxDeg')`

### Data Format

Float

# ERS Wear

This data represents the current wear percentage of the ERS system.

### Accessing the Data

For example: `return $prop('TelemetryPlugin.MyTeam1_ERSDeg')`

### Data Format

Float