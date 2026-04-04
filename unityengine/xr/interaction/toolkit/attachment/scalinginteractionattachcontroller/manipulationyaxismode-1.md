# ManipulationYAxisMode

Enum in [ScalingInteractionAttachController](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.md)

Inherits from `System.Enum`

## Summary


Mode for what the y-axis (up/down) of the manipulation input does when controlling the anchor.


```csharp
public enum ManipulationYAxisMode
{
    None,
    VerticalRotation,
    Translate,
    Scale,
    ScaleTranslate
}
```

## Members

|Name|Description|
|:---|:---|
|[None](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode.none.md)|Do not manipulate the anchor with y-axis input.|
|[Scale](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode.scale.md)|Scales the anchor over time (requires ExPresSXRInteractables).|
|[ScaleTranslate](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode.scaletranslate.md)|Scales the anchor over time with translation fallback if not a ExPresSXRInteractable.|
|[Translate](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode.translate.md)|Translate the anchor closer or further away over time.|
|[VerticalRotation](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode.verticalrotation.md)|Vertical rotation (pitch) of the anchor over time.|

## See Also

* [ScalingInteractionAttachController.manipulationYAxisMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode-2.md): Mode for what the y-axis (up/down) of the manipulation input does when controlling the anchor.

