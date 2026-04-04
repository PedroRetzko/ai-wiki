# TurnVisualizer

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueVisualizer\<V\>`](./expressxr.interaction.valuerangeinteractable.valuevisualizer.md)

## Summary


Defines the visualization for a turnable (door-)knob interactable.


```csharp
public class TurnVisualizer : ValueVisualizer<float>
```

## Enums

|Name|Description|
|:---|:---|
|[InteractorTurnType](./expressxr.interaction.valuerangeinteractable.turnvisualizer.interactorturntype.md)|Determines how a turn is calculated. Either by turning the controller/wrist (Forward) or by rotating around the up-axis (Direction).|

## Methods

|Name|Description|
|:---|:---|
|[DrawGizmos(Transform,float)](./expressxr.interaction.valuerangeinteractable.turnvisualizer.drawgizmos.md)|Reflects the state of the interactor with Gizmos. Called automatically by  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a> s in the `DrawGizmosSelected()`-function.|
|[GetVisualizedValue(IXRInteractable,IXRInteractor)](./expressxr.interaction.valuerangeinteractable.turnvisualizer.getvisualizedvalue.md)|Calculates a new value based on the constellation of a select interactable and the interactor. Called by a  <a href="expressxr.interaction.valuerangeinteractable.md">ExPresSXR.Interaction.ValueRangeInteractable</a>  automatically when updated with a grab.|
|[UpdateVisualization(float,IXRInteractable)](./expressxr.interaction.valuerangeinteractable.turnvisualizer.updatevisualization.md)|Updates the visualization based on the provided value. Should be called in the setter of the Value. In classes derived from  <code>BaseValueDescriptor</code>  call this automatically.|

## Properties

|Name|Description|
|:---|:---|
|[AngleRange](./expressxr.interaction.valuerangeinteractable.turnvisualizer.anglerange.md)|The angle between the minimal and maximal angle.|
|[FlipTurnDirection](./expressxr.interaction.valuerangeinteractable.turnvisualizer.flipturndirection.md)|If true, inverses the turn direction.|
|[PreviousTurnForward](./expressxr.interaction.valuerangeinteractable.turnvisualizer.previousturnforward.md)|Forward direction of the previous update.|
|[RawValue](./expressxr.interaction.valuerangeinteractable.turnvisualizer.rawvalue.md)|Raw value visualized. Ensured to be in the range between 0.0f and 1.0f (inclusive).|
|[TurnType](./expressxr.interaction.valuerangeinteractable.turnvisualizer.turntype.md)|How turning is performed.|

