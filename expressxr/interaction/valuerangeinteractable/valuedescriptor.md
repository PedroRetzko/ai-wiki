# ValueDescriptor<V>

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from `System.Object`

## Summary


This class is the base implementation of a value range to define the behavior of interpolating a value.
This is currently used to hold the information needed for ExPresS XR#s ValueRangeInteractables, such as Levers, sliders, ...

You can of course create your own range by inheriting from  <code>BaseValueDescriptor</code>  (NOT  <code>ValueDescriptor</code> !).
You'll need to implement the `ProcessNewValue()` function to handle and return new values as you like.
To define the bounds of your range also implement `IsMinValue()` and `IsMinValue()` to properly trigger the respective events.
Keep in mind, that a range may have multiple min/max values.
Make sure to add a `[System.Serializable]` attribute to your ValueDescriptor-class.

In case you want or to add attributes to your serialized value-field (like  <code>Float01Range</code> )
you'll need to  inherit from  <code>ValueDescriptor</code> . If you to that, you will need to implement the behavior
of the `Value` property yourself, setting your value to the return value of `ProcessNewValue()` and calling `HandleValueChange()`
with the **old** value. It is usually sufficient to call the 


```csharp
public abstract class ValueDescriptor<V>
```

## Type Parameters

|Name|Description|
|:---|:---|
|V|Class used to interpolate between.|

## Fields

|Name|Description|
|:---|:---|
|[OnMaxValue](./expressxr.interaction.valuerangeinteractable.valuedescriptor.onmaxvalue.md)|Emitted when the value is changed to a max value.  Be careful when using this event without snapping enabled as can get called multiple times while grabbing. A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.|
|[OnMinValue](./expressxr.interaction.valuerangeinteractable.valuedescriptor.onminvalue.md)|Emitted when the value is changed to a min value.  Be careful when using this event without snapping enabled as can get called multiple times while grabbing. A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.|
|[OnSnapped](./expressxr.interaction.valuerangeinteractable.valuedescriptor.onsnapped.md)|Emitted when a value is snapped.|
|[OnValueChanged](./expressxr.interaction.valuerangeinteractable.valuedescriptor.onvaluechanged.md)|Emitted when a value changed. Provides the new and old value respectively.|

## Methods

|Name|Description|
|:---|:---|
|[IsMaxValue()](./expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-1.md)|Checks if the current value is considered minimal.|
|[IsMaxValue(V)](./expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-2.md)|Checks if the provided value is considered maximal.|
|[IsMinValue()](./expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-1.md)|Checks if the current value is considered minimal.|
|[IsMinValue(V)](./expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-2.md)|Checks if the provided value is considered minimal.|
|[IsValueSnappingEnabled()](./expressxr.interaction.valuerangeinteractable.valuedescriptor.isvaluesnappingenabled.md)|Allows checking if snapping is enabled and is used internally to emit the correct events. This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.|
|[ResetValue()](./expressxr.interaction.valuerangeinteractable.valuedescriptor.resetvalue.md)|Resets the value to it's default.|

## Properties

|Name|Description|
|:---|:---|
|[DefaultMaxValue](./expressxr.interaction.valuerangeinteractable.valuedescriptor.defaultmaxvalue.md)|Accessor defining the default max value. There can be multiple max values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid max value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.ismaxvalue-2.md">IsMaxValue(V)</a> .|
|[DefaultMinValue](./expressxr.interaction.valuerangeinteractable.valuedescriptor.defaultminvalue.md)|Accessor defining the default min value. There can be multiple min values, but this is the one used in the editor for setting the value. Make sure it evaluates to a valid min value according to  <a href="expressxr.interaction.valuerangeinteractable.valuedescriptor.isminvalue-2.md">IsMinValue(V)</a> .|
|[Value](./expressxr.interaction.valuerangeinteractable.valuedescriptor.value.md)|Property for getting and setting the value. If you do *not* need to add custom attributes (like [Range(..)]) to your value field, you can use  <code>BaseValueDescriptor</code> , which has the property already set up. Otherwise you'll need to implement it yourself, making sure to call the same functions as in  <code>BaseValueDescriptor</code> , to ensure a correct behavior.|

