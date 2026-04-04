# Slider3DVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a three dimensional slider interactable.


```csharp
public class Slider3DVisualizer : ValueVisualizer<Vector3>
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,Vector3)](./expressxr.interaction.valuerangeinteractable.slider3dvisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.slider3dvisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[SetHandleGrabOffsetWithInteraction(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.slider3dvisualizer.sethandlegraboffsetwithinteraction.md)|Sets the grab offset with the given context of interactable and interactor.|
|[UpdateVisualization(Vector3,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.slider3dvisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

