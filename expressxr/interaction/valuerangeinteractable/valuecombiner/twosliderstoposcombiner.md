# TwoSlidersToPosCombiner

Class in [ExPresSXR.Interaction.ValueRangeInteractable.ValueCombiner](./expressxr.interaction.valuerangeinteractable.valuecombiner.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


This class is used to combine the values of two (float) slider
as there seems to be no easy way of adding multiple sliders as 
of determining which handle is currently selected. The result is
that both sliders always move.
Instead we use two float sliders and this script to combine them.


```csharp
public class TwoSlidersToPosCombiner : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnNewPosition](./expressxr.interaction.valuerangeinteractable.valuecombiner.twosliderstoposcombiner.onnewposition.md)|Event emitted when the value changes.|

## Properties

|Name|Description|
|:---|:---|
|[Value](./expressxr.interaction.valuerangeinteractable.valuecombiner.twosliderstoposcombiner.value.md)|Value that is manipulated by a slider each for the x- and z-axis. The value is a Vector3 to be used directly as position.|

