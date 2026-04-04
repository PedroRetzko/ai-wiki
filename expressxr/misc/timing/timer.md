# Timer

Class in [ExPresSXR.Misc.Timing](./expressxr.misc.timing.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A timer counting down time.


```csharp
public class Timer : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnPaused](./expressxr.misc.timing.timer.onpaused.md)|Event that is triggered when the timer is paused. The parameter is it is paused or not.|
|[OnStarted](./expressxr.misc.timing.timer.onstarted.md)|Event that is triggered when the timer was started. A started timer automatically be unpaused.|
|[OnTimeout](./expressxr.misc.timing.timer.ontimeout.md)|Event that is triggered when the timer times out.|

## Methods

|Name|Description|
|:---|:---|
|[PauseTimer()](./expressxr.misc.timing.timer.pausetimer.md)|Pauses the timer if possible.|
|[ResumeTimer()](./expressxr.misc.timing.timer.resumetimer.md)|Continues a paused timer or starts the timer using  <code>waitTime</code> .|
|[SetTimerPaused(bool)](./expressxr.misc.timing.timer.settimerpaused.md)|Pauses or unpauses the timer, maintaining it's current waitTime (and not starting it, if not running)|
|[StartTimer(float)](./expressxr.misc.timing.timer.starttimer.md)|(Re-)starts the timer with duration, setting waitTime in the process. If duration is less or equal to 0.0f the value of waitTime is used.|
|[StartTimerDefault()](./expressxr.misc.timing.timer.starttimerdefault.md)|Starts the timer using  <code>waitTime</code> .  Prevents the need to provide a value if invoked via UnityEvents.|
|[StopTimer()](./expressxr.misc.timing.timer.stoptimer.md)|Stops and resets the timer whilst not emitting the timeout event.|
|[UnpauseTimer()](./expressxr.misc.timing.timer.unpausetimer.md)|Unpauses the timer if possible.|

## Properties

|Name|Description|
|:---|:---|
|[AutoStart](./expressxr.misc.timing.timer.autostart.md)|If true, will start the timer during OnAwake()...|
|[Description](./expressxr.misc.timing.timer.description.md)|A description of the timer. No further use.|
|[OneShot](./expressxr.misc.timing.timer.oneshot.md)|If false, the timer will restart after timeout.|
|[RemainingTime](./expressxr.misc.timing.timer.remainingtime.md)|Returns the remaining time of the timer. If the timer is was not started or timed out, the value will be the value of TIMER_INACTIVE_WAIT_TIME.|
|[Running](./expressxr.misc.timing.timer.running.md)|If the timer is actively is counting down, meaning it was started and is not paused.|
|[TimerPaused](./expressxr.misc.timing.timer.timerpaused.md)|If the timer is paused or not.|
|[WaitTime](./expressxr.misc.timing.timer.waittime.md)|How long the timer takes to timeout. Must be greater than 0.0f.|

