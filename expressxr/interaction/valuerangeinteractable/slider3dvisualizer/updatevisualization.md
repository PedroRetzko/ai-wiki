# Slider3DVisualizer.UpdateVisualization(Vector3,IXRInteractable)

Method in [Slider3DVisualizer](./expressxr.interaction.valuerangeinteractable.slider3dvisualizer.md)

## Summary


Updates the visualization based on the provided value.
Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.


```csharp
public override void UpdateVisualization(Vector3 value, IXRInteractable interactable)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Vector3` value|Value to be displayed.|
|`UnityEngine.XR.Interaction.Toolkit.Interactables.IXRInteractable` interactable|Interactable to be manipulated.|

