# ValueRangeInteractable<T, U, V>

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from `UnityEngine.XR.Interaction.Toolkit.Interactables.XRBaseInteractable`

## Summary


An abstract interactable base class for selecting a value on a specific range with the option to snap a value.
The value as well as the behavior is described by a ValueDescriptor so that this class can be used with different types of ranges for creating sliders, levers, joysticks and more.
For creating a new range please refer to  <a href="expressxr.interaction.valuerangeinteractable.valuerangeinteractable.valuedescriptor.md">ValueDescriptor</a>  where you will also find some predefined ranges.

To create a new RangeInteractable create a new child class from this, providing both a value type and compatible ValueDescriptor.
You can then proceed with implementing the function `UpdateValueWithGrab()` to reflect the value change when the interactable is selected.
Make sure to set the value via 'Value = ...'.
Visual changes should ideally be done via a function call in the setter for the `Value`-property to reflect changes not only during a grab but every time the value of the interactable changes.
We advise you to also implement the `OnDrawGizmosSelected()`-function to indicate how your interactor behaves.
Please refer to other interactors if you need an example.

Last but not least you can create a Custom Editor for your interactable, else the  <code>ValueRangeInteractableEditor</code>  will be used.


```csharp
public abstract class ValueRangeInteractable<T, U, V> : XRBaseInteractable, IRangeInteractorInternal where T : ValueDescriptor<V> where U : ValueVisualizer<V>
```

## Fields

|Name|Description|
|:---|:---|
|[OnInputDisabled](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.oninputdisabled.md)|Emitted when input gets disabled.|
|[OnInputEnabled](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.oninputenabled.md)|Emitted when input gets enabled.|
|[OnMaxValue](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onmaxvalue.md)|Emitted when the current value is changed to a maximal value of the range.  Be careful when using this event without snapping enabled as can get called multiple times while grabbing. A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.|
|[OnMinValue](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onminvalue.md)|Emitted when the current value is changed to a minimal value of the range.  Be careful when using this event without snapping enabled as can get called multiple times while grabbing. A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.|
|[OnSnapped](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onsnapped.md)|Emitted every time the current value is snapped to a new position.|
|[OnValueChanged](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onvaluechanged.md)|Emitted if the value changes dynamically (i.e. when the interactor is moved). The first value is the new, the second the old value.|
|[OnValueChangedSingle](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onvaluechangedsingle.md)|Emitted if the value changes dynamically (i.e. when the interactor is moved). Passes the new value.|
|[OnValueReset](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onvaluereset.md)|Emitted when the value gets reset.|
|[OnValueSelected](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.onvalueselected.md)|Emitted when the interactable is released, returning the currently selected value.|

## Methods

|Name|Description|
|:---|:---|
|[InternalUpdateValue()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.internalupdatevalue.md)|Update value to allow editing from the editor.|
|[IsHoverableBy(IXRHoverInteractor)](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.ishoverableby.md)|Determines if the interactable can be hovered by an IXRHoverInteractor.|
|[IsSelectableBy(IXRSelectInteractor)](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.isselectableby.md)|Determines if the interactable can be selected by an IXRSelectInteractor.|
|[OnDrawGizmosSelected()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.ondrawgizmosselected.md)|Calls the gizmo representation of the selected visualizer.|
|[ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase)](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.processinteractable.md)|Updates the interactable and allowing to implement custom functionality by calling the UpdateValueWithGrab if it is being grabbed.|
|[ResetValue()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.resetvalue.md)|Resets to the default (raw) value of the range.|
|[SetValueToMaxValue()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.setvaluetomaxvalue.md)|Sets the value to the maximum value of the range.|
|[SetValueToMinValue()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.setvaluetominvalue.md)|Sets the value to the minimum value of the range.|
|[ToString()](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.tostring.md)|Returns the current value as string.|

## Properties

|Name|Description|
|:---|:---|
|[AllowNearFarInteraction](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.allownearfarinteraction.md)|If enabled allows NearFarInteractors to be treats as valid Direct Interactor. It is recommended to set the max interaction distance to the size of near interaction volume, as we can not differentiate hovers from it and the ray.|
|[InputDisabled](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.inputdisabled.md)|If enabled, the button will refuse input and will stay in the up-position.|
|[Value](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.value.md)|Accessor for the current value of the ValueDescriptor.|
|[ValueDescriptor](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.valuedescriptor.md)|Describes the value and behavior of the manipulated value.|
|[ValueVisualizer](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.valuevisualizer.md)|Describes the value and behavior of the manipulated value.|

