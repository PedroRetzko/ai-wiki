# BaseValueDescriptor<V>

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueDescriptor\<V\>`](./expressxr.interaction.valuerangeinteractable.valuedescriptor.md)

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
public abstract class BaseValueDescriptor<V> : ValueDescriptor<V>
```

## Type Parameters

|Name|Description|
|:---|:---|
|V|Class used to interpolate between.|

## Properties

|Name|Description|
|:---|:---|
|[Value](./expressxr.interaction.valuerangeinteractable.basevaluedescriptor.value.md)|Property for getting and setting the value. If you do *not* need to add custom attributes (like [Range(..)]) to your value field, you can use  <code>BaseValueDescriptor</code> , which has the property already set up. Otherwise you'll need to implement it yourself, making sure to call the same functions as in  <code>BaseValueDescriptor</code> , to ensure a correct behavior.|

