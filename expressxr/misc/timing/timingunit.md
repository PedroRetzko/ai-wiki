# TimingUnit

Class in [ExPresSXR.Misc.Timing](./expressxr.misc.timing.md)

Inherits from `System.Object`

## Summary


Represents the internal logic of a timer counting down time.

Must be updated manually to process. This should ideally be done in the `FixedUpdate()` function providing `Time.fixedDeltaTime`.
*Important*: Declare **and** instantiate the timing unit to prevent null errors: `private TimingUnit _timingUnit = new();`


```csharp
public class TimingUnit
```

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_WAIT_TIME](./expressxr.misc.timing.timingunit.default_wait_time.md)|Default wait time.|
|[OnStarted](./expressxr.misc.timing.timingunit.onstarted.md)|Event that is triggered when the timer was started. A started timer automatically be unpaused.|
|[OnTimeout](./expressxr.misc.timing.timingunit.ontimeout.md)|Event that is triggered when the timer times out.|
|[TIMER_INACTIVE_WAIT_TIME](./expressxr.misc.timing.timingunit.timer_inactive_wait_time.md)|Value of `remainingTime` when the timer is not active.|
|[TIMER_USE_DEFAULT_WAIT_TIME](./expressxr.misc.timing.timingunit.timer_use_default_wait_time.md)|Value used internally to signal starting with the default wait time. Can be any value less or equal to zero.|

## Methods

|Name|Description|
|:---|:---|
|[StartTimer(float)](./expressxr.misc.timing.timingunit.starttimer.md)|(Re-)starts the timer with duration, setting waitTime in the process. If duration is less or equal to 0.0f the value of waitTime is used.|
|[StopTimer()](./expressxr.misc.timing.timingunit.stoptimer.md)|Stops and resets the timer whilst not emitting the timeout event.|
|[UpdateTimer(float)](./expressxr.misc.timing.timingunit.updatetimer.md)|Updates the timer. Must be called in the (Fixed)Update function of your MonoBehavior to work.|

## Properties

|Name|Description|
|:---|:---|
|[RemainingTime](./expressxr.misc.timing.timingunit.remainingtime.md)|Returns the remaining time of the timer. If the timer is was not started or timed out, the value will be the value of TIMER_INACTIVE_WAIT_TIME.|
|[Running](./expressxr.misc.timing.timingunit.running.md)|If the timer is actively is counting down, meaning it was started and is not paused.|
|[WaitTime](./expressxr.misc.timing.timingunit.waittime.md)|How long the timer takes to timeout. Must be greater than 0.0f.|

