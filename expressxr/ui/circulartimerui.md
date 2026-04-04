# CircularTimerUi

Class in [ExPresSXR.UI](./expressxr.ui.md)

Inherits from [`TimerUi`](./expressxr.ui.timerui.md)

## Summary


Visualizes an ExPresSXR Timer as a filling circle with an optional display of time and text.

The visuals can be customized in various ways such as counting up or down as well as smooth or tick movement based on time or steps.
To further control the timing of the visuals both text and progress can be rounded independently.
It is recommended to use the same `RoundType` if both use the `CountType` is the same.
With `FillDirection` being set to `Down` these values are recommended based on `RoundType`:
- Smooth: Ceil (Text), None (Fill)
- TickNum: Ceil (Both)
- TickTime: Floor (Both)


```csharp
public class CircularTimerUi : TimerUi
```

## Classes

|Name|Description|
|:---|:---|
|[FillSettings](./expressxr.ui.circulartimerui.fillsettings.md)|A helper class to hold the settings for the visualization of the circular timer.|

## Enums

|Name|Description|
|:---|:---|
|[FillDirection](./expressxr.ui.circulartimerui.filldirection.md)|The way progress is visualized, either as counting up or counting down.|
|[ProgressType](./expressxr.ui.circulartimerui.progresstype.md)|The type of progress visualization.|

## Methods

|Name|Description|
|:---|:---|
|[ResetVisualization()](./expressxr.ui.circulartimerui.resetvisualization.md)|Resets the visualization.|

