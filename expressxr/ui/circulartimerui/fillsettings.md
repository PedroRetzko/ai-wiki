# FillSettings

Class in [CircularTimerUi](./expressxr.ui.circulartimerui.md)

Inherits from `System.Object`

## Summary


A helper class to hold the settings for the visualization of the circular timer.


```csharp
public class FillSettings
```

## Fields

|Name|Description|
|:---|:---|
|[FillDirection](./expressxr.ui.circulartimerui.fillsettings.filldirection.md)|The direction in which the fill image fills up.|
|[FillType](./expressxr.ui.circulartimerui.fillsettings.filltype.md)|The type of progress visualization.|
|[RoundType](./expressxr.ui.circulartimerui.fillsettings.roundtype.md)|How the remaining time is displayed (i.e. count up or down).|
|[tickFrequency](./expressxr.ui.circulartimerui.fillsettings.tickfrequency.md)|The tick frequency for the tick-based visualization. Will be interpreted as seconds if 'fillType' is set to 'TickTime'. If 'fillType' is set to 'TickNum' the value is interpreted as number of ticks. Has no effect if `fillType` is set to `Smooth` or set to a value equal or below zero.|

## Methods

|Name|Description|
|:---|:---|
|[ResetVisualization()](./expressxr.ui.circulartimerui.fillsettings.resetvisualization.md)|Resets the visualization to the default state (fill amount 0).|
|[UpdateCaps()](./expressxr.ui.circulartimerui.fillsettings.updatecaps.md)|Updates the visibility of the caps.|
|[UpdateColors()](./expressxr.ui.circulartimerui.fillsettings.updatecolors.md)|Updates the colors set for the visualization.|
|[UpdateVisualization(float,float)](./expressxr.ui.circulartimerui.fillsettings.updatevisualization.md)|Updates the visualization of the timer according to the remaining time and overall wait time.|

## Properties

|Name|Description|
|:---|:---|
|[CapsEnabled](./expressxr.ui.circulartimerui.fillsettings.capsenabled.md)|If the caps shown at the ends of the progress meter to round the ends.|
|[Color](./expressxr.ui.circulartimerui.fillsettings.color.md)|Color of the fill meter and the caps.|
|[EndCapImage](./expressxr.ui.circulartimerui.fillsettings.endcapimage.md)|The image used to visualize the end cap of the timer.|
|[FillImage](./expressxr.ui.circulartimerui.fillsettings.fillimage.md)|The image used to visualize the fill of the timer. Should be of Image Type 'Filled' for correct visualization.|
|[HideCapsIfNotRunning](./expressxr.ui.circulartimerui.fillsettings.hidecapsifnotrunning.md)|If the caps will be hidden when the timer is not running and the fill amount is 0.|
|[StartCapImage](./expressxr.ui.circulartimerui.fillsettings.startcapimage.md)|The image used to visualize the start cap of the timer.|

