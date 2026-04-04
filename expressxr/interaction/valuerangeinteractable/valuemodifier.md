# ExPresSXR.Interaction.ValueRangeInteractable.ValueModifier Namespace

## Summary

Classes for modifying values and types of value range interactables.


## Classes

|Name|Description|
|:---|:---|
|[BaseValueRangeModifier<U, V>](./expressxr.interaction.valuerangeinteractable.valuemodifier.basevaluerangemodifier.md)|Implements the basic behavior of modifying a ValueRange and emitting a new event with this value. All you need to do is to implement the `GetModifiedValue()` function and it connect the  'ValueChanged(Single, Single)'-event of your interactable.|
|[BlendShapeModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.blendshapemodifier.md)|Allows scaling a normalized float value between the min (0.0f) and max value (1.0f) to be used by a BlendShape.|
|[Float01ThresholdModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.float01thresholdmodifier.md)|Allows checking if a normalized float is above/below a threshold|
|[FloatCustomRangeModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.floatcustomrangemodifier.md)|Allows scaling a normalized float value range between a customizable min and max value.|
|[FormatFloatModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.formatfloatmodifier.md)|Allows converting a normalized float to a string whilst passing it to a format string.|
|[PingPongBlendShapeModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.pingpongblendshapemodifier.md)|Allows scaling a normalized float value range between a min and max value.|

