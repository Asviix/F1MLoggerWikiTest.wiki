# Functions

This page details the different functions that you can use to make your life easier handling data
Note: This can only be run in Javascript.

## How to add functions?

### 1. Easy Method

![addFunctionEasy](https://github.com/user-attachments/assets/eacde1ab-e0b1-4164-b6b8-fab8bafb7bae)

You can add javascript code that will only run once to avoid overhead, you can put all your functions in here.

### Advanced Method

![addFunctionAdvanced](https://github.com/user-attachments/assets/b3c5783f-2e77-4f4d-b072-c5de10abdc67)

You can include global JS extensions, you can edit the file by clicking `View Directory` and then add the functions in here.

This method is preferred if you are going to use a lot of functions, as it will reduce Overhead and CPU Usage.

## Functions

### Raw Time to Time Values

This functions returns the Raw Time found in game (usually <seconds.milliseconds>) to a proper SimHub time value with no rounding.

```
function formatRaceTime(totalSeconds) {
    const minutes = Math.floor(totalSeconds / 60);
    const remainingSeconds = totalSeconds % 60;
    const seconds = Math.floor(remainingSeconds);
    const milliseconds = (remainingSeconds - seconds).toFixed(15).substring(2);
    const paddedMinutes = String(minutes).padStart(2, '0');
    const paddedSeconds = String(seconds).padStart(2, '0');
    
    return `${paddedMinutes}:${paddedSeconds}.${milliseconds}`;
}
```