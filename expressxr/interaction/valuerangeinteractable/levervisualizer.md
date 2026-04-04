# LeverVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a lever interactable that rotates around back and forth (around the x-axis).


```csharp
public class LeverVisualizer : ValueVisualizer<float>
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,float)](./expressxr.interaction.valuerangeinteractable.levervisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.levervisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[UpdateVisualization(float,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.levervisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

## Properties

|Name|Description|
|:---|:---|
|[AngleRange](./expressxr.interaction.valuerangeinteractable.levervisualizer.anglerange.md)|The angle between the minimal and maximal angle.|

