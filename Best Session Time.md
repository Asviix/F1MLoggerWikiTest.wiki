# Best Session Time

This data represents the best time recorded across the session.

## 1. Accessing the Data
`return $prop('TelemetryPlugin.bestSessionTime')`

## 1.1. Data Format
`92.0780029296875` for 5 minutes, 24 seconds, and decimals.

## 1.2. Rounding
NCalc automatically rounds values with high decimal numbers, use javascript if you want full precision

## 1.3. How to format
You can use the function in [[Functions]] `Raw Time to Time Values` to convert the raw time to a formatted time with full precision

You can also use SimHub's `secondstotimespan()` function to return it in usable SimHub's Timespan Value.

### 1.3.1. Example
`return formatRaceTime($prop('TelemetryPlugin.bestSessionTime'))` returns the time in a fully precise string.

`return secondstotimespan($prop('TelemetryPlugin.bestSessionTime'))` returns the time in SimHub's Timespan format.