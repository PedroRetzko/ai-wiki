# Slider3DSphereVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a three dimensional slider interactable with a spherical shape.


```csharp
public class Slider3DSphereVisualizer : ValueVisualizer<Vector3>
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,Vector3)](./expressxr.interaction.valuerangeinteractable.slider3dspherevisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.slider3dspherevisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[SetHandleGrabOffsetWithInteraction(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.slider3dspherevisualizer.sethandlegraboffsetwithinteraction.md)|Adjusts the grab offset with the current interaction.|
|[UpdateVisualization(Vector3,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.slider3dspherevisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

