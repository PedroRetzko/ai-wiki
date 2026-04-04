# SliderVisualizer.GetVisualizedValue(IXRInteractable,IXRInteractor)

Method in [SliderVisualizer](./expressxr.interaction.valuerangeinteractable.slidervisualizer.md)

## Summary


Calculates a new value based on the constellation of a select interactable and the interactor.
Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.


```csharp
public override float GetVisualizedValue(IXRInteractable interactable, IXRInteractor interactor)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.XR.Interaction.Toolkit.Interactables.IXRInteractable` interactable|Interactable grabbed.|
|`UnityEngine.XR.Interaction.Toolkit.Interactors.IXRInteractor` interactor|Interactor grabbing.|

## Returns

The new value.

