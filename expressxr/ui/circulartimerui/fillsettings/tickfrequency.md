# FillSettings.tickFrequency

Field in [FillSettings](./expressxr.ui.circulartimerui.fillsettings.md)

## Summary


The tick frequency for the tick-based visualization.
Will be interpreted as seconds if 'fillType' is set to 'TickTime'.
If 'fillType' is set to 'TickNum' the value is interpreted as number of ticks.
Has no effect if `fillType` is set to `Smooth` or set to a value equal or below zero.


```csharp
public int tickFrequency = 1;
```

