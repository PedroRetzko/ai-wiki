# ScrewVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`TurnVisualizer`](./expressxr.interaction.valuerangeinteractable.turnvisualizer.md)

## Summary


Defines the visualization for a turn interactable that also translates up and down.


```csharp
public class ScrewVisualizer : TurnVisualizer
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,float)](./expressxr.interaction.valuerangeinteractable.screwvisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[UpdateVisualization(float,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.screwvisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

