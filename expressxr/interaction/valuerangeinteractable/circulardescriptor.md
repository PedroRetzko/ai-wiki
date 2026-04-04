# CircularDescriptor

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueDescriptor\<V\>`](./expressxr.interaction.valuerangeinteractable.valuedescriptor.md)

## Summary


A range to interpolate the magnitude of a Vector2 between -1.0f and 1.0f (both inclusive), whilst supporting snapping.


```csharp
public class CircularDescriptor : ValueDescriptor<Vector2>
```

## Methods

|Name|Description|
|:---|:---|
|[IsMaxValue(Vector2)](./expressxr.interaction.valuerangeinteractable.circulardescriptor.ismaxvalue.md)|Checks if the provided value is considered maximal.|
|[IsMinValue(Vector2)](./expressxr.interaction.valuerangeinteractable.circulardescriptor.isminvalue.md)|Checks if the provided value is considered minimal.|
|[IsValueSnappingEnabled()](./expressxr.interaction.valuerangeinteractable.circulardescriptor.isvaluesnappingenabled.md)|Allows checking if snapping is enabled and is used internally to emit the correct events. This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.|
|[SetValue(Vector2,float)](./expressxr.interaction.valuerangeinteractable.circulardescriptor.setvalue.md)|Sets the value based on the direction and magnitude provided.|

## Properties

|Name|Description|
|:---|:---|
|[DefaultMaxValue](./expressxr.interaction.valuerangeinteractable.circulardescriptor.defaultmaxvalue.md)|Accessor defining the default max value. There can be multiple max values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid max value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-2.md">IsMaxValue(V)</a> .|
|[DefaultMinValue](./expressxr.interaction.valuerangeinteractable.circulardescriptor.defaultminvalue.md)|Accessor defining the default min value. There can be multiple min values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid min value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-2.md">IsMinValue(V)</a> .|
|[EnforceSnap](./expressxr.interaction.valuerangeinteractable.circulardescriptor.enforcesnap.md)|If true, no snapping will be performed, even if snaps are configured. This can be used to have a smooth motion  and only snap in certain situations like after a grab has been released.|
|[NumSteps](./expressxr.interaction.valuerangeinteractable.circulardescriptor.numsteps.md)|Number of evenly spaced steps of the magnitude to snap the value to. Anything below 1 will deactivate snapping.|
|[RawDirection](./expressxr.interaction.valuerangeinteractable.circulardescriptor.rawdirection.md)|The raw direction to point too. This value does not need to be normalized and the coordinates can be both positive and negative.|
|[RawMagnitude](./expressxr.interaction.valuerangeinteractable.circulardescriptor.rawmagnitude.md)|The actual magnitude of the Value.|
|[Value](./expressxr.interaction.valuerangeinteractable.circulardescriptor.value.md)|Inheriting directly from  <code>ValueDescriptor</code>  and redefining value here to add the Range-attribute.|

