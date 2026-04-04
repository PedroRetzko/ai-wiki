# DelayTimer

Class in [ExPresSXR.Misc.Timing](./expressxr.misc.timing.md)

Inherits from [`Timer`](./expressxr.misc.timing.timer.md)

## Summary


A timer with an initial delay.


```csharp
public class DelayTimer : Timer
```

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_DELAY](./expressxr.misc.timing.delaytimer.default_delay.md)|Default delay time.|
|[OnDelayStarted](./expressxr.misc.timing.delaytimer.ondelaystarted.md)|Event that is triggered when the delay timer starts (i.e. the timer is started).|
|[OnDelayTimeout](./expressxr.misc.timing.delaytimer.ondelaytimeout.md)|Event that is triggered when the delay timer times out (i.e. the actual timer starts).|

## Methods

|Name|Description|
|:---|:---|
|[StartTimer(float,float)](./expressxr.misc.timing.delaytimer.starttimer-2.md)|(Re-)starts the timer with duration, setting waitTime in the process. If duration is less or equal to 0.0f the value of waitTime is used.|
|[StartTimer(float)](./expressxr.misc.timing.delaytimer.starttimer-1.md)|(Re-)starts the timer with duration, setting waitTime in the process. If duration is less or equal to 0.0f the value of waitTime is used.|
|[StopTimer()](./expressxr.misc.timing.delaytimer.stoptimer.md)|Stops and resets the timer whilst not emitting the timeout event.|

## Properties

|Name|Description|
|:---|:---|
|[Delayed](./expressxr.misc.timing.delaytimer.delayed.md)|Returns if the timer is currently delaying.|
|[RemainingDelay](./expressxr.misc.timing.delaytimer.remainingdelay.md)|Returns the remaining time of the timer. If the timer is was not started or timed out, the value will be the value of TIMER_INACTIVE_WAIT_TIME.|
|[Running](./expressxr.misc.timing.delaytimer.running.md)|If the timer is actively is counting down, meaning it was started and is not paused.|
|[StartDelay](./expressxr.misc.timing.delaytimer.startdelay.md)|Delay until the timer stats. Must be greater than 0.0f.|

