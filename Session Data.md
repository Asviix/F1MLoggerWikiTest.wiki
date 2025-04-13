- [Time Elapsed](#time-elapsed)
    - [Accessing the Data](#accessing-the-data)
    - [Data Format](#data-format)
    - [How to Format](#how-to-format)
      - [Example](#example)
- [Track Name](#track-name)
    - [Accessing the Data](#accessing-the-data-1)
    - [Data Format](#data-format-1)
- [Best Session Time](#best-session-time)
    - [Accessing the Data](#accessing-the-data-2)
    - [Data Format](#data-format-2)
    - [How to Format](#how-to-format-1)
      - [Example](#example-1)
- [Rubber Percentage](#rubber-percentage)
    - [Accessing the Data](#accessing-the-data-3)
    - [Data Format](#data-format-3)
    - [How to Format](#how-to-format-2)
- [Session Type](#session-type)
    - [Accessing the Data](#accessing-the-data-4)
    - [Data Format](#data-format-4)
    - [Possible Values](#possible-values)
- [Session Type Short](#session-type-short)
    - [Accessing the Data](#accessing-the-data-5)
    - [Data Format](#data-format-5)
    - [Possible Values](#possible-values-1)
- [Air Temperature](#air-temperature)
    - [Accessing the Data](#accessing-the-data-6)
    - [Data Format](#data-format-6)
- [Track Temperature](#track-temperature)
    - [Accessing the Data](#accessing-the-data-7)
    - [Data Format](#data-format-7)
- [Weather](#weather)
    - [Accessing the Data](#accessing-the-data-8)
    - [Data Format](#data-format-8)
    - [Possible Values](#possible-values-2)


# Time Elapsed

This data reprensents the number of seconds elapsed in the current session.

### Accessing the Data
`return $prop('F1Manager.session.timeElapsed')`

### Data Format
`324` for 5 minutes, 24 seconds. --> Integer

### How to Format
You can use `secondstotimespan()` to convert the time in seconds to a `00:00:00` format

#### Example
`return secondstotimespan($prop('F1Manager.session.timeElapsed'))` returns the time in a proper format.

# Track Name

This data reprensents the track name in a string format

### Accessing the Data
`return $prop('F1Manager.session.trackName')`

### Data Format
String

# Best Session Time

This data represents the best time recorded across the session.

### Accessing the Data
`return $prop('F1Manager.session.bestSessionTime')`

### Data Format
Float  
`92.0780029296875` for 5 minutes, 24 seconds, and decimals.

### How to Format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example
`return formatRaceTime($prop('F1Manager.session.bestSessionTime'))` returns the time in a fully precise string.

`return secondstotimespan($prop('F1Manager.session.bestSessionTime'))` returns the time in SimHub's Timespan format.

# Rubber Percentage

This data reprensents the amount of rubber on track.

### Accessing the Data
`return $prop('F1Manager.session.rubberState')`

### Data Format
`0.67` this data is between 0 (0%) and 1 (100%) --> Integer

### How to Format
Just multiply it by 100 to get the percentage value of the rubber on track.

# Session Type

This data represents the type of session currently being run.

### Accessing the Data
`return $prop('F1Manager.session.sessionType')`

### Data Format
String

### Possible Values
- "Practice 1"
- "Practice 2"
- "Practice 3"
- "Qualifying 1"
- "Qualifying 2"
- "Qualifying 3"
- "Race"
- "Sprint"
- "Sprint Qualifying 1"
- "Sprint Qualifying 2"
- "Sprint Qualifying 3"

# Session Type Short

This data represents the short form of the session type.

### Accessing the Data
`return $prop('F1Manager.session.sessionTypeShort')`

### Data Format
String

### Possible Values
- "P1"
- "P2"
- "P3"
- "Q1"
- "Q2"
- "Q3"
- "R"
- "S"
- "SQ1"
- "SQ2"
- "SQ3"

# Air Temperature

This data reprensents the current Air Temperature in the session in C°.

### Accessing the Data
return $prop('F1Manager.session.airTemp')

### Data Format
`29.2793369293213` --> Float

# Track Temperature

This data reprensents the current track temperature in C°.

### Accessing the Data
`return $prop('F1Manager.session.trackTemp')`

### Data Format
`41.4749984741211` --> Float

# Weather

This data reprensents the current weather in the session.

### Accessing the Data
`return $prop('F1Manager.session.weather')`

### Data Format
String

### Possible Values
- "Sunny"
- "Partly Sunny"
- "Cloudy"
- "Light Rain"
- "Moderate Rain"
- "Heavy Rain"