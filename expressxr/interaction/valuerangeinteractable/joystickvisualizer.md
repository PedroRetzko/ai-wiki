# JoystickVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a joystick interactable.


```csharp
public class JoystickVisualizer : ValueVisualizer<Vector2>
```

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,Vector2)](./expressxr.interaction.valuerangeinteractable.joystickvisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.joystickvisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[UpdateVisualization(Vector2,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.joystickvisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

## Properties

|Name|Description|
|:---|:---|
|[AngleRange](./expressxr.interaction.valuerangeinteractable.joystickvisualizer.anglerange.md)|Maximal angle to lean the joystick in any direction from the center.|

