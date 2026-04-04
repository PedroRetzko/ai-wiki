# ValueVisualizer.UpdateVisualization(V,IXRInteractable)

Method in [ValueVisualizer\<V\>](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Updates the visualization based on the provided value.
Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.


```csharp
public abstract void UpdateVisualization(V value, IXRInteractable interactable);
```

## Parameters

|Name|Description|
|:---|:---|
|`V` value|Value to be displayed.|
|`UnityEngine.XR.Interaction.Toolkit.Interactables.IXRInteractable` interactable|Interactable to be manipulated.|

