# Button

Class in [ExPresSXR.Interaction.ValueRangeInteractable](./expressxr.interaction.valuerangeinteractable.md)

Inherits from [`ValueRangeInteractable\<T, U, V\>`](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.md)

## Summary


Defines a button interactable.


```csharp
public class Button : ValueRangeInteractable<ButtonDescriptor, ButtonVisualizer, float>
```

## Fields

|Name|Description|
|:---|:---|
|[OnButtonPressReset](./expressxr.interaction.valuerangeinteractable.button.onbuttonpressreset.md)|Emitted when the toggle mode of the button has changed.|
|[OnPressed](./expressxr.interaction.valuerangeinteractable.button.onpressed.md)|Emitted when the button is pressed not in toggle mode.|
|[OnReleased](./expressxr.interaction.valuerangeinteractable.button.onreleased.md)|Emitted when the button is released not in toggle mode.|
|[OnToggleModeChanged](./expressxr.interaction.valuerangeinteractable.button.ontogglemodechanged.md)|Emitted when the toggle mode of the button has changed.|
|[OnTogglePressed](./expressxr.interaction.valuerangeinteractable.button.ontogglepressed.md)|Emitted when the button is pressed and toggled to the down position.|
|[OnToggleReleased](./expressxr.interaction.valuerangeinteractable.button.ontogglereleased.md)|Emitted when the button is released and toggled to the up position.|

## Methods

|Name|Description|
|:---|:---|
|[InternalEmitPressedSignal()](./expressxr.interaction.valuerangeinteractable.button.internalemitpressedsignal.md)|Used in the editor. Emits the pressed event.|
|[InternalEmitReleasedSignal()](./expressxr.interaction.valuerangeinteractable.button.internalemitreleasedsignal.md)|Used in the editor. Emits the release event.|
|[InternalEmitTogglePressedSignal()](./expressxr.interaction.valuerangeinteractable.button.internalemittogglepressedsignal.md)|Used in the editor. Emits the toggle pressed event.|
|[InternalEmitToggleReleasedSignal()](./expressxr.interaction.valuerangeinteractable.button.internalemittogglereleasedsignal.md)|Used in the editor. Emits the toggle released event.|
|[InternalForceNextPressState()](./expressxr.interaction.valuerangeinteractable.button.internalforcenextpressstate.md)|Used in the editor. Allows changing the repress timeout of the value descriptor.|
|[IsHoverableBy(IXRHoverInteractor)](./expressxr.interaction.valuerangeinteractable.button.ishoverableby.md)|Determines if the interactable can be hovered by an IXRHoverInteractor.|
|[IsSelectableBy(IXRSelectInteractor)](./expressxr.interaction.valuerangeinteractable.button.isselectableby.md)|Determines if the interactable can be selected by an IXRSelectInteractor.|
|[ResetButtonPress()](./expressxr.interaction.valuerangeinteractable.button.resetbuttonpress.md)|Resets the button pressed state. Use it instead of the "ResetValue()" with toggle mode to ensure the correct toggle state.|
|[ResetValue()](./expressxr.interaction.valuerangeinteractable.button.resetvalue.md)|Resets to the default (raw) value of the range.|
|[SetValueToMaxValue()](./expressxr.interaction.valuerangeinteractable.button.setvaluetomaxvalue.md)|Sets the value to the maximum value of the range.|
|[SetValueToMinValue()](./expressxr.interaction.valuerangeinteractable.button.setvaluetominvalue.md)|Sets the value to the minimum value of the range.|
|[UpdateValueVisualization()](./expressxr.interaction.valuerangeinteractable.button.updatevaluevisualization.md)|Function wrapper that wraps the function calls for the different toggle modes.|

## Properties

|Name|Description|
|:---|:---|
|[MaxInteractionDistance](./expressxr.interaction.valuerangeinteractable.button.maxinteractiondistance.md)|Max distance to to an interactor to be able to interact with the button. This is a hack for being able to determine if the button is hovered near or far.|
|[Pressed](./expressxr.interaction.valuerangeinteractable.button.pressed.md)|Current pressed state.|
|[ToggleMode](./expressxr.interaction.valuerangeinteractable.button.togglemode.md)|If the button press is pressed normally or should toggle.|
|[Value](./expressxr.interaction.valuerangeinteractable.button.value.md)|Accessor for the current value of the ValueDescriptor. Overwritten whether|

