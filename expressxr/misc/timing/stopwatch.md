# Stopwatch

Class in [ExPresSXR.Misc.Timing](./expressxr.misc.timing.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A stopwatch allowing to measure the time from a start time.


```csharp
public class Stopwatch : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[INACTIVE_STOP_TIME](./expressxr.misc.timing.stopwatch.inactive_stop_time.md)|Returned by currentStopTime if he stopwatch was not started yet.|

## Methods

|Name|Description|
|:---|:---|
|[StartTimeMeasurement()](./expressxr.misc.timing.stopwatch.starttimemeasurement.md)|Starts a time measurement with the stopwatch. Updates the startTime when already running.|
|[StopTimeMeasurement(bool)](./expressxr.misc.timing.stopwatch.stoptimemeasurement.md)|Stops and resets the stopwatch, returns the final time measurement in seconds.|

## Properties

|Name|Description|
|:---|:---|
|[AutoStart](./expressxr.misc.timing.stopwatch.autostart.md)|If true, will start the stopwatch during OnAwake().|
|[CurrentStopTime](./expressxr.misc.timing.stopwatch.currentstoptime.md)|How long the stopwatch is currently running or INACTIVE_STOP_TIME if not started.|
|[Running](./expressxr.misc.timing.stopwatch.running.md)|Is true if the stopwatch is currently measuring time.|
|[StartTime](./expressxr.misc.timing.stopwatch.starttime.md)|Stops and resets the stopwatch, returns the final time measurement.|

