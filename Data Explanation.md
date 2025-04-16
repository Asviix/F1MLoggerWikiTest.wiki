## Available Properties

Below is a list of all available properties, divided into categories. These properties can be accessed using SimHub's Jint scripting engine.

### Session Properties
| Property Name       | Type   | Description                          | Example Access (Jint)                  | Historical Data Access                          |
|---------------------|--------|--------------------------------------|----------------------------------------|-----------------------------------------------|
| `TimeElapsed`       | float  | Time elapsed in the session          | `$prop(F1ManagerPlotter.TimeElapsed)`   | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.timeElapsed)` |
| `TrackName`         | string | Name of the track                   | `$prop(F1ManagerPlotter.TrackName)`     | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.trackName)` |
| `BestSessionTime`   | float  | Best time in the session             | `$prop(F1ManagerPlotter.BestSessionTime)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.bestSessionTime)` |
| `RubberState`       | int    | Rubber state on the track            | `$prop(F1ManagerPlotter.RubberState)`   | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.rubber)` |
| `SessionType`       | string | Type of the session                  | `$prop(F1ManagerPlotter.SessionType)`   | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.sessionType)` |
| `SessionTypeShort`  | string | Short type of the session            | `$prop(F1ManagerPlotter.SessionTypeShort)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.sessionTypeShort)` |
| `AirTemp`           | float  | Air temperature                      | `$prop(F1ManagerPlotter.AirTemp)`       | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.weather.airTemp)` |
| `TrackTemp`         | float  | Track temperature                    | `$prop(F1ManagerPlotter.TrackTemp)`     | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.weather.trackTemp)` |
| `Weather`           | string | Weather conditions                   | `$prop(F1ManagerPlotter.Weather)`       | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.session.weather.weather)` |

### Driver Properties
| Property Name           | Type   | Description                          | Example Access (Jint)                  | Historical Data Access                          |
|-------------------------|--------|--------------------------------------|----------------------------------------|-----------------------------------------------|
| `<CarName>_Position`    | int    | Driver's position in the race        | `$prop(F1ManagerPlotter.<CarName>_Position)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.position)` |
| `<CarName>_DriverNumber`| int    | Driver's number                      | `$prop(F1ManagerPlotter.<CarName>_DriverNumber)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.driverNumber)` |
| `<CarName>_PitStopStatus`| string| Current pit stop status              | `$prop(F1ManagerPlotter.<CarName>_PitStopStatus)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.pitstopStatus)` |
| `<CarName>_TurnNumber`  | int    | Current turn number                  | `$prop(F1ManagerPlotter.<CarName>_TurnNumber)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.status.turnNumber)` |
| `<CarName>_CurrentLap`  | int    | Current lap number                   | `$prop(F1ManagerPlotter.<CarName>_CurrentLap)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.status.currentLap)` |
| `<CarName>_CurrentLapTime`| float| Current lap time                     | `$prop(F1ManagerPlotter.<CarName>_CurrentLapTime)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.currentLapTime)` |
| `<CarName>_DriverBestLap`| float | Driver's best lap time               | `$prop(F1ManagerPlotter.<CarName>_DriverBestLap)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.driverBestLap)` |
| `<CarName>_LastLapTime` | float  | Last lap time                        | `$prop(F1ManagerPlotter.<CarName>_LastLapTime)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.lastLapTime)` |
| `<CarName>_LastS1Time`  | float  | Last sector 1 time                   | `$prop(F1ManagerPlotter.<CarName>_LastS1Time)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.sectors.lastS1Time)` |
| `<CarName>_LastS2Time`  | float  | Last sector 2 time                   | `$prop(F1ManagerPlotter.<CarName>_LastS2Time)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.sectors.lastS2Time)` |
| `<CarName>_LastS3Time`  | float  | Last sector 3 time                   | `$prop(F1ManagerPlotter.<CarName>_LastS3Time)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.timings.sectors.lastS3Time)` |

### Car Properties
| Property Name           | Type   | Description                          | Example Access (Jint)                  | Historical Data Access                          |
|-------------------------|--------|--------------------------------------|----------------------------------------|-----------------------------------------------|
| `<CarName>_Speed`       | int    | Speed in km/h                        | `$prop(F1ManagerPlotter.<CarName>_Speed)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.speed)` |
| `<CarName>_Rpm`         | int    | Engine RPM                           | `$prop(F1ManagerPlotter.<CarName>_Rpm)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.rpm)` |
| `<CarName>_Gear`        | int    | Current gear                         | `$prop(F1ManagerPlotter.<CarName>_Gear)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.gear)` |
| `<CarName>_Charge`      | float  | ERS charge level                     | `$prop(F1ManagerPlotter.<CarName>_Charge)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.charge)` |
| `<CarName>_Fuel`        | float  | Fuel level                           | `$prop(F1ManagerPlotter.<CarName>_Fuel)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.fuel)` |
| `<CarName>_PaceMode`    | string | Current pace mode                    | `$prop(F1ManagerPlotter.<CarName>_PaceMode)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.modes.paceMode)` |
| `<CarName>_FuelMode`    | string | Current fuel mode                    | `$prop(F1ManagerPlotter.<CarName>_FuelMode)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.modes.fuelMode)` |
| `<CarName>_ERSMode`     | string | Current ERS mode                     | `$prop(F1ManagerPlotter.<CarName>_ERSMode)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.modes.ersMode)` |
| `<CarName>_DRSMode`     | string | Current DRS mode                     | `$prop(F1ManagerPlotter.<CarName>_DRSMode)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.modes.drsMode)` |
| `<CarName>_EngineTemp`  | float  | Engine temperature                   | `$prop(F1ManagerPlotter.<CarName>_EngineTemp)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.components.engine.engineTemp)` |
| `<CarName>_EngineDeg`   | float  | Engine wear                          | `$prop(F1ManagerPlotter.<CarName>_EngineDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.components.engine.engineDeg)` |
| `<CarName>_GearboxDeg`  | float  | Gearbox wear                         | `$prop(F1ManagerPlotter.<CarName>_GearboxDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.components.gearbox.gearboxDeg)` |
| `<CarName>_ERSDeg`      | float  | ERS wear                             | `$prop(F1ManagerPlotter.<CarName>_ERSDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.components.ers.ersDeg)` |

### Tyre Properties
| Property Name           | Type   | Description                          | Example Access (Jint)                  | Historical Data Access                          |
|-------------------------|--------|--------------------------------------|----------------------------------------|-----------------------------------------------|
| `<CarName>_TyreCompound`| string | Tyre compound                        | `$prop(F1ManagerPlotter.<CarName>_TyreCompound)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.compound)` |
| `<CarName>_flTemp`      | float  | Front-left tyre temperature          | `$prop(F1ManagerPlotter.<CarName>_flTemp)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.temperature.flTemp)` |
| `<CarName>_frTemp`      | float  | Front-right tyre temperature         | `$prop(F1ManagerPlotter.<CarName>_frTemp)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.temperature.frTemp)` |
| `<CarName>_rlTemp`      | float  | Rear-left tyre temperature           | `$prop(F1ManagerPlotter.<CarName>_rlTemp)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.temperature.rlTemp)` |
| `<CarName>_rrTemp`      | float  | Rear-right tyre temperature          | `$prop(F1ManagerPlotter.<CarName>_rrTemp)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.temperature.rrTemp)` |
| `<CarName>_flDeg`       | float  | Front-left tyre wear                 | `$prop(F1ManagerPlotter.<CarName>_flDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.wear.flDeg)` |
| `<CarName>_frDeg`       | float  | Front-right tyre wear                | `$prop(F1ManagerPlotter.<CarName>_frDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.wear.frDeg)` |
| `<CarName>_rlDeg`       | float  | Rear-left tyre wear                  | `$prop(F1ManagerPlotter.<CarName>_rlDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.wear.rlDeg)` |
| `<CarName>_rrDeg`       | float  | Rear-right tyre wear                 | `$prop(F1ManagerPlotter.<CarName>_rrDeg)` | `$prop(F1ManagerPlotter.F1Manager.<CarName>.History.Lap<LapNumber>.Turns.<TurnNumber>.telemetry.driver.car.tyres.wear.rrDeg)` |

### Formatting Data
Some properties may require formatting for better usability:

- **TimeElapsed**: This value is in seconds. To convert it to `minutes:seconds` format:
  ```javascript
  let timeElapsed = $prop(F1ManagerPlotter.TimeElapsed);
  let formattedTime = Math.floor(timeElapsed / 60) + ":" + (timeElapsed % 60).toFixed(0).padStart(2, "0");
  ```

- **Other Time Values** (e.g., `CurrentLapTime`, `LastLapTime`, `DriverBestLap`): These values are in `seconds.milliseconds`. To convert them to `minutes:seconds:milliseconds` format:
  ```javascript
  let timeValue = $prop(F1ManagerPlotter.<CarName>_CurrentLapTime);
  let minutes = Math.floor(timeValue / 60);
  let seconds = Math.floor(timeValue % 60);
  let milliseconds = Math.round((timeValue % 1) * 1000);
  let formattedTime = `${minutes}:${seconds.toString().padStart(2, "0")}.${milliseconds.toString().padStart(3, "0")}`;
  ```

- **Using SimHub's Built-in Function**: SimHub provides a built-in function `secondstotimespan(seconds)` for converting any time value into a readable format. For example:
  ```javascript
  let formattedTime = secondstotimespan($prop(F1ManagerPlotter.<CarName>_CurrentLapTime));
  ```

- **Truncating Decimals**: To truncate a number to a specific number of decimal places:
  ```javascript
  function truncateToDecimals(value, decimals) {
    let factor = Math.pow(10, decimals);
    return Math.floor(value * factor) / factor;
  }
  let truncatedValue = truncateToDecimals($prop(F1ManagerPlotter.<CarName>_Charge), 2); // Example: Truncate to 2 decimals
  ```

### Note
To use this plugin to its full potential, a basic understanding of JavaScript is recommended.
