# Time Elapsed

This data reprensents the number of seconds elapsed in the current session.

## 1. Accessing the Data
`return $prop('TelemetryPlugin.timeElapsed')`

## 1.1. Data Format
`324` for 5 minutes, 24 seconds.

## 1.2. How to format
You can use `secondstotimespan()` to convert the time in seconds to a `00:00:00` format

### 1.3.1. Example
`return secondstotimespan($prop('TelemetryPlugin.timeElapsed'))` returns the time in a proper format.