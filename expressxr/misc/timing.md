# ExPresSXR.Misc.Timing Namespace

## Summary

Classes for timing.


## Classes

|Name|Description|
|:---|:---|
|[DelayTimer](./expressxr.misc.timing.delaytimer.md)|A timer with an initial delay.|
|[Stopwatch](./expressxr.misc.timing.stopwatch.md)|A stopwatch allowing to measure the time from a start time.|
|[Timer](./expressxr.misc.timing.timer.md)|A timer counting down time.|
|[TimingUnit](./expressxr.misc.timing.timingunit.md)|Represents the internal logic of a timer counting down time.  Must be updated manually to process. This should ideally be done in the `FixedUpdate()` function providing `Time.fixedDeltaTime`. *Important*: Declare **and** instantiate the timing unit to prevent null errors: `private TimingUnit _timingUnit = new();`|

