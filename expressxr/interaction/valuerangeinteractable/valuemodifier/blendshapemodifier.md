# BlendShapeModifier

Class in [ExPresSXR.Interaction.ValueRangeInteractable.ValueModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.md)

Inherits from [`BaseValueRangeModifier\<U, V\>`](./expressxr.interaction.valuerangeinteractable.valuemodifier.basevaluerangemodifier.md)

## Summary


Allows scaling a normalized float value between the min (0.0f) and max value (1.0f) to be used by a BlendShape.


```csharp
public class BlendShapeModifier : BaseValueRangeModifier<float, float>
```

## Fields

|Name|Description|
|:---|:---|
|[OnNewBlendShapeValue](./expressxr.interaction.valuerangeinteractable.valuemodifier.blendshapemodifier.onnewblendshapevalue.md)|Event emitted with the modified value.|

## Methods

|Name|Description|
|:---|:---|
|[EmitModifiedValue(float,float)](./expressxr.interaction.valuerangeinteractable.valuemodifier.blendshapemodifier.emitmodifiedvalue.md)|Callback for the interactor events like OnValueChanged.|

