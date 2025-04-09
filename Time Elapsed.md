# Time Elapsed

This data reprensents the number of seconds elapsed in the current session.

## Accessing the Data
`[TelemetryPlugin.timeElapsed]`

## Data Format
`324` for 5 minutes, 24 seconds.

## How to format
You can use `secondstotimespan()` to convert the time in seconds to a `00:00:00` format

##### Example
`secondstotimespan([TelemetryPlugin.timeElapsed])` returns the time in a proper format.