# Vector3Descriptor

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`BaseValueDescriptor\<V\>`](./expressxr.interaction.valuerangeinteractable.basevaluedescriptor.md)

## Summary


A range to interpolate each individually coordinate a Vector3 between 0.0f and 1.0f (both inclusive), whilst supporting snapping.


```csharp
public class Vector3Descriptor : BaseValueDescriptor<Vector3>
```

## Methods

|Name|Description|
|:---|:---|
|[IsMaxValue(Vector3)](./expressxr.interaction.valuerangeinteractable.vector3descriptor.ismaxvalue.md)|Checks if the provided value is considered maximal.|
|[IsMinValue(Vector3)](./expressxr.interaction.valuerangeinteractable.vector3descriptor.isminvalue.md)|Checks if the provided value is considered minimal.|
|[IsValueSnappingEnabled()](./expressxr.interaction.valuerangeinteractable.vector3descriptor.isvaluesnappingenabled.md)|Allows checking if snapping is enabled and is used internally to emit the correct events. This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.|

## Properties

|Name|Description|
|:---|:---|
|[DefaultMaxValue](./expressxr.interaction.valuerangeinteractable.vector3descriptor.defaultmaxvalue.md)|Accessor defining the default max value. There can be multiple max values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid max value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-2.md">IsMaxValue(V)</a> .|
|[DefaultMinValue](./expressxr.interaction.valuerangeinteractable.vector3descriptor.defaultminvalue.md)|Accessor defining the default min value. There can be multiple min values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid min value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-2.md">IsMinValue(V)</a> .|
|[EnforceSnap](./expressxr.interaction.valuerangeinteractable.vector3descriptor.enforcesnap.md)|If true, no snapping will be performed, even if snaps are configured. This can be used to have a smooth motion  and only snap in certain situations like after a grab has been released.|
|[NumSteps](./expressxr.interaction.valuerangeinteractable.vector3descriptor.numsteps.md)|Number of evenly spaced steps along the respective axis to snap the value to. Anything below 1 will deactivate snapping.|

