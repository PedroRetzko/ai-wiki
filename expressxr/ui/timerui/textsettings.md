# TextSettings

Class in [TimerUi](./expressxr.ui.timerui.md)

Inherits from `System.Object`

## Summary


A helper class to hold the settings for the visualization text of a timer.


```csharp
public class TextSettings
```

## Fields

|Name|Description|
|:---|:---|
|[CountType](./expressxr.ui.timerui.textsettings.counttype.md)|How the remaining time is displayed (i.e. count up or down).|
|[DEFAULT_TIME_DISPLAY_FORMAT](./expressxr.ui.timerui.textsettings.default_time_display_format.md)|Default format for displaying the remaining time. Uses `string.Format`. Any occurrence of '{0}' will be replaced with the time.|
|[ShowMilliseconds](./expressxr.ui.timerui.textsettings.showmilliseconds.md)|If only seconds or also milliseconds should be displayed.|
|[TextEnabled](./expressxr.ui.timerui.textsettings.textenabled.md)|If the text should be shown.|
|[TimeDisplayFormatter](./expressxr.ui.timerui.textsettings.timedisplayformatter.md)|A format string how the time is displayed. Uses `string.Format`. Any occurrence of '{0}' will be replaced with the time.|
|[TimeoutText](./expressxr.ui.timerui.textsettings.timeouttext.md)|Text displayed when the timer times out or isn't running.|
|[TimeRoundType](./expressxr.ui.timerui.textsettings.timeroundtype.md)|How the remaining time is rounded when being displayed.|

## Methods

|Name|Description|
|:---|:---|
|[ResetVisualization()](./expressxr.ui.timerui.textsettings.resetvisualization.md)|Resets the visualization.|
|[UpdateColors()](./expressxr.ui.timerui.textsettings.updatecolors.md)|Updates the text color.|
|[UpdateVisualization(float,float)](./expressxr.ui.timerui.textsettings.updatevisualization.md)|Updates the visualization of the time.|

## Properties

|Name|Description|
|:---|:---|
|[Color](./expressxr.ui.timerui.textsettings.color.md)|Color of the text.|
|[Text](./expressxr.ui.timerui.textsettings.text.md)|Text to display the time.|

