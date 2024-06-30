# Value Descriptor

*abstract generic class in ExPresSXR.Interaction.ValueRangeInteractable*  


## Description

An **abstract** class along with several implementation that describe a value on a certain range - usually normalized in the ranges [0.0f, 1.0f] or [-1.0f, 1.0f].  
it is used by [ValueRangeInteractable](/Interaction/Interactables/ValueRangeInteractable.md) to describe their current value and how it behaves to modifications.
The actual modification of the range is done however done by a [ValueVisualizer](/Interaction/Interactables/Helpers/ValueVisualizer.md) associated with the interactable.

The descriptor's interface supports an option for snapping which needs to be implemented as desired. It is recommended to use `RuntimeUtils.GetValue01Stepped()` to get a stepped value and scale it accordingly.

There are already an number of variants pre-implemented which are listed below. If you want to create your own you will need to implement the abstract functions and override the virtual functions as you like.  
Depending on your needs choose either the `ValueDescriptor` or `BaseValueDescriptor` to inherit from. The latter already implements a value field and the required getter and setter logic for easier inheritance. This extra step is done to avoid mistakes but also allow adding attributes to the fields, like the `Float01Descriptor`.  
The main logic for updating the value should be located in the `ProcessValue(V newValue)`-function which ultimately sets the value using the **setter** `Value = ...`. `ProcessValue()` is automatically called by the [ValueRangeInteractable](/Interaction/Interactables/ValueRangeInteractable.md).  
For the events to work properly, you will need to implement the functions `IsMinValue(V value)` and `IsMaxValue(V value)` to return true if a value is considered minimal or maximal. There can be multiple minimum and maximum values!  
If you are supporting snapping also implement `IsValueSnappingEnabled()` or simply always return `false`.


## Variants

These variants are already implemented (located at *Assets/Scripts/Interaction/ValueRangeInteractables/Base/ValueDescriptor.cs*):

- `BaseValueDescriptor<V> : ValueDescriptor<V>`: Implements a default getter and setter of the value property while defining a `_value` field.  
*It can be used as default class to inherit from, if the value does not have to have attributes.*
- `Float01Descriptor : ValueDescriptor<float>`: A range to interpolate a float between 0.0f and 1.0f (both inclusive), whilst supporting snapping.
- `Vector2Descriptor : BaseValueDescriptor<Vector2>`: A range to interpolate each individually coordinate a Vector2 between 0.0f and 1.0f (both inclusive), whilst supporting snapping.
- `CircularDescriptor : ValueDescriptor<Vector2>`: A range to interpolate the magnitude of a Vector2 between -1.0f and 1.0f (both inclusive), whilst supporting snapping.
- `Vector3Descriptor : BaseValueDescriptor<Vector3>`: A range to interpolate each individually coordinate a Vector3 between 0.0f and 1.0f (both inclusive), whilst supporting snapping.
- `SphereDescriptor : BaseValueDescriptor<Vector3>`: A range to interpolate the magnitude of a Vector3 between 0.0f and 1.0f (both inclusive), whilst supporting snapping.
- `DirectionDescriptor : BaseValueDescriptor<Vector3>`: A range reflecting a normalized the direction as Vector3.


## Members

### Public Properties

- `abstract V Value`: Property for getting and setting the value.  
If you do *not* need to add custom attributes (like [Range(..)]) to your value field, you can use <see cref="BaseValueDescriptor"/>, which has the property already set up. Otherwise you'll need to implement it yourself, making sure to call the same functions as in <see cref="BaseValueDescriptor"/>, to ensure a correct behavior.


### Public Methods

- `abstract V ProcessNewValue(V newValue)`: Use this function to handle new value (e.g. clamping or snapping) your value and setting it to the value property: 'Value = ...'
- `bool IsMinValue()`: Checks if the current value is considered minimal.
- `abstract bool IsMinValue(V value)`: Checks if the provided value is considered minimal.
- `bool IsMaxValue()`: Checks if the current value is considered maximal.
- `abstract bool IsMaxValue(V value)`: Checks if the provided value is considered maximal.
- `virtual void ResetValue()`: Resets the value to it's default.
- `abstract bool IsValueSnappingEnabled()`: Allows checking if snapping is enabled and is used internally to emit the correct events. This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.


### Protected Methods

- `virtual void HandleValueChange(V oldValue)`: Emits value change events based on the current <see cref="Value"/> and <see cref="oldValue"/>.  
*Used internally to emit the respective events.*


### Events

- `UnityEvent<V> OnMinValue`: Emitted when a min value is set.
- `UnityEvent<V> OnMaxValue`: Emitted when a max value is set.
- `UnityEvent<V> OnSnapped`: Emitted when a value is snapped.
- `UnityEvent<V, V> OnValueChanged`: Emitted when a value changed. Provides the new and old value respectively.