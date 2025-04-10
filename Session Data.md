# Time Elapsed

This data reprensents the number of seconds elapsed in the current session.

### Accessing the Data
`return $prop('TelemetryPlugin.timeElapsed')`

### Data Format
`324` for 5 minutes, 24 seconds. --> Integer

### How to Format
You can use `secondstotimespan()` to convert the time in seconds to a `00:00:00` format

#### Example
`return secondstotimespan($prop('TelemetryPlugin.timeElapsed'))` returns the time in a proper format.

# Track Name

This data reprensents the track name in a string format

### Accessing the Data
`return $prop('TelemetryPlugin.trackName')`

### Data Format
String

# Best Session Time

This data represents the best time recorded across the session.

### Accessing the Data
`return $prop('TelemetryPlugin.bestSessionTime')`

### Data Format
Float  
`92.0780029296875` for 5 minutes, 24 seconds, and decimals.

### How to Format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

#### Example
`return formatRaceTime($prop('TelemetryPlugin.bestSessionTime'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.bestSessionTime'))` returns the time in SimHub's Timespan format.

# Rubber Percentage

This data reprensents the amount of rubber on track.

### Accessing the Data
return $prop('TelemetryPlugin.rubberState')

### Data Format
`0.67` this data is between 0 (0%) and 1 (100%) --> Integer

### How to Format
Just multiply it by 100 to get the percentage value of the rubber on track.

# Air Temperature

This data reprensents the current Air Temperature in the session in C°.

### Accessing the Data
return $prop('TelemetryPlugin.airTemp')

### Data Format
`29.2793369293213` --> Float

# Track Temperature

This data reprensents the current track temperature in C°.

### Accessing the Data
`return $prop('TelemetryPlugin.trackTemp')`

### Data Format
`41.4749984741211` --> Float

# Weather

This data reprensents the current weather in the session.

### Accessing the Data
`return $prop('TelemetryPlugin.weather')`

### Data Format
String

### Possible Values
- "Sunny"
- "Partly Sunny"
- "Cloudy"
- "Light Rain"
- "Moderate Rain"
- "Heavy Rain"