# ButtonVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a slider interactable along the x-axis.


```csharp
public class ButtonVisualizer : ValueVisualizer<float>
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,float)](./expressxr.interaction.valuerangeinteractable.buttonvisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.buttonvisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[RecordHoverStartHeight(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.buttonvisualizer.recordhoverstartheight.md)|Records the hover start height of an interaction.|
|[UpdateVisualization(float,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.buttonvisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|
|[UpdateVisualizationWithToggle(float,bool,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.buttonvisualizer.updatevisualizationwithtoggle.md)|Displays the pressed state of a button if in toggle mode.|

