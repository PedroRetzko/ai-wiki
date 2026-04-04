# DelayTimer.StartTimer(float,float)

Method in [DelayTimer](./expressxr.misc.timing.delaytimer.md)

## Summary


(Re-)starts the timer with duration, setting waitTime in the process.
If duration is less or equal to 0.0f the value of waitTime is used.


```csharp
public virtual void StartTimer(float duration = -1.0f, float delay = -1.0f)
```

## Parameters

|Name|Description|
|:---|:---|
|`float` duration|The duration the timer will run.  If the value is zero or negative the  <code>waitTime</code>  will be used. Default: -1.0f|
|`float` delay|The delay the timer will run.  If the value is zero or negative the  <code>startDelay</code>  will be used. Default: -1.0f|

