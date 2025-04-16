## Available Properties

Below is a list of all available properties, divided into categories. These properties can be accessed using SimHub's Jint scripting engine.

### Session Properties
| Property Name       | Type   | Description                          | Example Access (Jint)          |
|---------------------|--------|--------------------------------------|--------------------------------|
| `TimeElapsed`       | float  | Time elapsed in the session          | `data.GetProperty("TimeElapsed")` |
| `TrackName`         | string | Name of the track                   | `data.GetProperty("TrackName")` |
| `BestSessionTime`   | float  | Best time in the session             | `data.GetProperty("BestSessionTime")` |
| `RubberState`       | int    | Rubber state on the track            | `data.GetProperty("RubberState")` |
| `SessionType`       | string | Type of the session                  | `data.GetProperty("SessionType")` |
| `SessionTypeShort`  | string | Short type of the session            | `data.GetProperty("SessionTypeShort")` |
| `AirTemp`           | float  | Air temperature                      | `data.GetProperty("AirTemp")` |
| `TrackTemp`         | float  | Track temperature                    | `data.GetProperty("TrackTemp")` |
| `Weather`           | string | Weather conditions                   | `data.GetProperty("Weather")` |

### Driver Properties
| Property Name           | Type   | Description                          | Example Access (Jint)          |
|-------------------------|--------|--------------------------------------|--------------------------------|
| `<CarName>_Position`    | int    | Driver's position in the race        | `data.GetProperty("Ferrari1_Position")` |
| `<CarName>_DriverNumber`| int    | Driver's number                      | `data.GetProperty("Ferrari1_DriverNumber")` |
| `<CarName>_PitStopStatus`| string| Current pit stop status              | `data.GetProperty("Ferrari1_PitStopStatus")` |
| `<CarName>_TurnNumber`  | int    | Current turn number                  | `data.GetProperty("Ferrari1_TurnNumber")` |
| `<CarName>_CurrentLap`  | int    | Current lap number                   | `data.GetProperty("Ferrari1_CurrentLap")` |
| `<CarName>_CurrentLapTime`| float| Current lap time                     | `data.GetProperty("Ferrari1_CurrentLapTime")` |
| `<CarName>_DriverBestLap`| float | Driver's best lap time               | `data.GetProperty("Ferrari1_DriverBestLap")` |
| `<CarName>_LastLapTime` | float  | Last lap time                        | `data.GetProperty("Ferrari1_LastLapTime")` |
| `<CarName>_LastS1Time`  | float  | Last sector 1 time                   | `data.GetProperty("Ferrari1_LastS1Time")` |
| `<CarName>_LastS2Time`  | float  | Last sector 2 time                   | `data.GetProperty("Ferrari1_LastS2Time")` |
| `<CarName>_LastS3Time`  | float  | Last sector 3 time                   | `data.GetProperty("Ferrari1_LastS3Time")` |

### Car Properties
| Property Name           | Type   | Description                          | Example Access (Jint)          |
|-------------------------|--------|--------------------------------------|--------------------------------|
| `<CarName>_Speed`       | int    | Speed in km/h                        | `data.GetProperty("Ferrari1_Speed")` |
| `<CarName>_Rpm`         | int    | Engine RPM                           | `data.GetProperty("Ferrari1_Rpm")` |
| `<CarName>_Gear`        | int    | Current gear                         | `data.GetProperty("Ferrari1_Gear")` |
| `<CarName>_Charge`      | float  | ERS charge level                     | `data.GetProperty("Ferrari1_Charge")` |
| `<CarName>_Fuel`        | float  | Fuel level                           | `data.GetProperty("Ferrari1_Fuel")` |
| `<CarName>_PaceMode`    | string | Current pace mode                    | `data.GetProperty("Ferrari1_PaceMode")` |
| `<CarName>_FuelMode`    | string | Current fuel mode                    | `data.GetProperty("Ferrari1_FuelMode")` |
| `<CarName>_ERSMode`     | string | Current ERS mode                     | `data.GetProperty("Ferrari1_ERSMode")` |
| `<CarName>_DRSMode`     | string | Current DRS mode                     | `data.GetProperty("Ferrari1_DRSMode")` |
| `<CarName>_EngineTemp`  | float  | Engine temperature                   | `data.GetProperty("Ferrari1_EngineTemp")` |
| `<CarName>_EngineDeg`   | float  | Engine wear                          | `data.GetProperty("Ferrari1_EngineDeg")` |
| `<CarName>_GearboxDeg`  | float  | Gearbox wear                         | `data.GetProperty("Ferrari1_GearboxDeg")` |
| `<CarName>_ERSDeg`      | float  | ERS wear                             | `data.GetProperty("Ferrari1_ERSDeg")` |

### Tyre Properties
| Property Name           | Type   | Description                          | Example Access (Jint)          |
|-------------------------|--------|--------------------------------------|--------------------------------|
| `<CarName>_TyreCompound`| string | Tyre compound                        | `data.GetProperty("Ferrari1_TyreCompound")` |
| `<CarName>_flTemp`      | float  | Front-left tyre temperature          | `data.GetProperty("Ferrari1_flTemp")` |
| `<CarName>_frTemp`      | float  | Front-right tyre temperature         | `data.GetProperty("Ferrari1_frTemp")` |
| `<CarName>_rlTemp`      | float  | Rear-left tyre temperature           | `data.GetProperty("Ferrari1_rlTemp")` |
| `<CarName>_rrTemp`      | float  | Rear-right tyre temperature          | `data.GetProperty("Ferrari1_rrTemp")` |
| `<CarName>_flDeg`       | float  | Front-left tyre wear                 | `data.GetProperty("Ferrari1_flDeg")` |
| `<CarName>_frDeg`       | float  | Front-right tyre wear                | `data.GetProperty("Ferrari1_frDeg")` |
| `<CarName>_rlDeg`       | float  | Rear-left tyre wear                  | `data.GetProperty("Ferrari1_rlDeg")` |
| `<CarName>_rrDeg`       | float  | Rear-right tyre wear                 | `data.GetProperty("Ferrari1_rrDeg")` |

### Formatting Data
Some properties may require formatting for better usability:

- **TimeElapsed**: This value is in seconds. To convert it to `minutes:seconds` format:
  ```javascript
  let timeElapsed = data.GetProperty("TimeElapsed");
  let formattedTime = Math.floor(timeElapsed / 60) + ":" + (timeElapsed % 60).toFixed(0).padStart(2, "0");
  ```

- **Other Time Values** (e.g., `CurrentLapTime`, `LastLapTime`, `DriverBestLap`): These values are in `seconds.milliseconds`. To convert them to `minutes:seconds:milliseconds` format:
  ```javascript
  let timeValue = data.GetProperty("Ferrari1_CurrentLapTime");
  let minutes = Math.floor(timeValue / 60);
  let seconds = Math.floor(timeValue % 60);
  let milliseconds = Math.round((timeValue % 1) * 1000);
  let formattedTime = `${minutes}:${seconds.toString().padStart(2, "0")}.${milliseconds.toString().padStart(3, "0")}`;
  ```

- **Using SimHub's Built-in Function**: SimHub provides a built-in function `secondstotimespan(seconds)` for converting any time value into a readable format. For example:
  ```javascript
  let formattedTime = secondstotimespan(data.GetProperty("Ferrari1_CurrentLapTime"));
  ```

- **Truncating Decimals**: To truncate a number to a specific number of decimal places:
  ```javascript
  function truncateToDecimals(value, decimals) {
    let factor = Math.pow(10, decimals);
    return Math.floor(value * factor) / factor;
  }
  let truncatedValue = truncateToDecimals(data.GetProperty("Ferrari1_Charge"), 2); // Example: Truncate to 2 decimals
  ```

### Note
To use this plugin to its full potential, a basic understanding of JavaScript is recommended.
