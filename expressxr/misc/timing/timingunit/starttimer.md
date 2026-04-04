# TimingUnit.StartTimer(float)

Method in [TimingUnit](./expressxr.misc.timing.timingunit.md)

## Summary


(Re-)starts the timer with duration, setting waitTime in the process.
If duration is less or equal to 0.0f the value of waitTime is used.


```csharp
public void StartTimer(float duration = TIMER_USE_DEFAULT_WAIT_TIME)
```

## Parameters

|Name|Description|
|:---|:---|
|`float` duration|The duration the timer will run.  If the value is zero or negative the  <code>waitTime</code>  will be used. Default: -1.0f|

