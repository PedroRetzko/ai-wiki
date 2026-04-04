# DirectionDescriptor

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`BaseValueDescriptor\<V\>`](./expressxr.interaction.valuerangeinteractable.basevaluedescriptor.md)

## Summary


A range to interpolate a direction Vector3 having a magnitude of 1.0f, whilst supporting snapping.


```csharp
public class DirectionDescriptor : BaseValueDescriptor<Vector3>
```

## Methods

|Name|Description|
|:---|:---|
|[IsMaxValue(Vector3)](./expressxr.interaction.valuerangeinteractable.directiondescriptor.ismaxvalue.md)|Checks if the provided value is considered maximal.|
|[IsMinValue(Vector3)](./expressxr.interaction.valuerangeinteractable.directiondescriptor.isminvalue.md)|Checks if the provided value is considered minimal.|
|[IsValueSnappingEnabled()](./expressxr.interaction.valuerangeinteractable.directiondescriptor.isvaluesnappingenabled.md)|Allows checking if snapping is enabled and is used internally to emit the correct events. This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.|

## Properties

|Name|Description|
|:---|:---|
|[DefaultMaxValue](./expressxr.interaction.valuerangeinteractable.directiondescriptor.defaultmaxvalue.md)|Accessor defining the default max value. There can be multiple max values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid max value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-2.md">IsMaxValue(V)</a> .|
|[DefaultMinValue](./expressxr.interaction.valuerangeinteractable.directiondescriptor.defaultminvalue.md)|Accessor defining the default min value. There can be multiple min values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid min value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-2.md">IsMinValue(V)</a> .|

