# FadeRect

Class in [ExPresSXR.UI](./expressxr.ui.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A HUD Canvas item that can be faded between a certain color (default: black) and transparency.
These fades can either be done over a certain time or instantaneous.

It is set to be rendered in layer `UI Always on Top`, meaning it can be used as a full screen fade.

When used in the context of an XR Rig, the rig provides convenience functions to fade in and out.


```csharp
public class FadeRect : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnFadeCompleted](./expressxr.ui.faderect.onfadecompleted.md)|Emitted when any fade was completed (excluding instant ones).|
|[OnFadeToClearCompleted](./expressxr.ui.faderect.onfadetoclearcompleted.md)|Emitted when a fade to clear was completed (excluding instant ones).|
|[OnFadeToColorCompleted](./expressxr.ui.faderect.onfadetocolorcompleted.md)|Emitted when a fade to color was completed (excluding instant ones).|

## Methods

|Name|Description|
|:---|:---|
|[FadeToClear()](./expressxr.ui.faderect.fadetoclear.md)|Starts a fade to color with the default duration.|
|[FadeToClearInstant()](./expressxr.ui.faderect.fadetoclearinstant.md)|Starts a fade to clear instantaneously. Active fades will be canceled.|
|[FadeToClearWithDuration(float)](./expressxr.ui.faderect.fadetoclearwithduration.md)|Starts a fade to clear with the specified duration.|
|[FadeToColor()](./expressxr.ui.faderect.fadetocolor.md)|Starts a fade to color with the default duration.|
|[FadeToColorInstant()](./expressxr.ui.faderect.fadetocolorinstant.md)|Starts a fade to color instantaneously. Active fades will be canceled.|
|[FadeToColorWithDuration(float)](./expressxr.ui.faderect.fadetocolorwithduration.md)|Starts a fade to color with the specified duration.|

## Properties

|Name|Description|
|:---|:---|
|[DefaultFadeToClearTime](./expressxr.ui.faderect.defaultfadetocleartime.md)|Duration in seconds of a fade to transparent.|
|[DefaultFadeToColorTime](./expressxr.ui.faderect.defaultfadetocolortime.md)|Duration in seconds of a fade to black.|
|[FadeColor](./expressxr.ui.faderect.fadecolor.md)|The color to be faded to. Default is Transparent Black (`new(0.0f, 0.0f, 0.0f, 0.0f`).|
|[ScreenCompletelyHidden](./expressxr.ui.faderect.screencompletelyhidden.md)|If the screen is completely hidden meaning opacity of the fade rect is 1.0f.|
|[ScreenCompletelyVisible](./expressxr.ui.faderect.screencompletelyvisible.md)|If the screen is completely visible meaning opacity of the fade rect is 0.0f.|

