# ValueRangeModifier

*abstract generic class in ExPresSXR.Interaction.ValueRangeInteractable.ValueRangeModifier*  


## Description

Classes to modify the value of an ValueRangeInteractable OnValueChanged event to get a more broad range of values.
This can for example be used to scale a normalized value between 0.0f and 1.0f to 0.0f and 100.0f so that it can be used to directly control a BlendShape of a Mesh.
The system also allows conversion of a value.

## Variants

These variants are already implemented (located at *Assets/Scripts/Interaction/ValueRangeInteractables/ValueRangeModifier/...*):

- `BaseValueRangeModifier<U, V>`: Implements the basic behavior, finding the ValueRangeInteractable and emitting the an event if the value changes.  
All you need to do is implement the `GetModifiedValue()` function.
- `BlendShapeModifier : BaseValueRangeModifier<float, float>`: Scales a normalized value on the range [0.0f - 100.0f] to be used as for manipulating a blend shape.
- `Float01ThresholdModifier : BaseValueRangeModifier<float, bool>`: Allows scaling a normalized float value range between a customizable min and max value.
- `FormatFloatModifier : BaseValueRangeModifier<float, string>`: Allows converting a normalized float to a string whilst passing it to a format string.
- `PingPongBlendShapeModifier : BlendShapeModifier`: Moves a value back and forth on a scale of [0.0f - 100.0f] to be used as a manipulating a blend shape going back and forth.


## Members

### Abstract Methods

- `abstract V GetModifiedValue(V value)`: Slider used to manipulate the x-axis.

### Events

- `UnityEvent<V> OnNewValue`: Event emitted when the value changes.