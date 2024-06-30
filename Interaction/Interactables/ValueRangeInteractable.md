# Value Range Interactable

*abstract generic class in ExPresSXR.Interaction.Interactables / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable / implements IRangeInteractorInternal*  
*Generic Types <T, U, V> are T : ValueDescriptor<V>, U : ValueVisualizer<V>*  
*Implemented Interactables creatable via ExPresS XR/Interaction/Interactables/...*


## Description

An abstract interactable base class for selecting a value from  a specific range with the option to snap a value.
The value as well as the behavior is described by a [ValueDescriptor](/Interaction/Interactables/Helpers/ValueDescriptor.md) so that this class can be used with different types of ranges for creating sliders, levers, joysticks and more.
For creating a new range please refer to the documentation of the [ValueDescriptor](/Interaction/Interactables/Helpers/ValueDescriptor.md) where you will also find some predefined ranges.

The visualization but also manipulation through interaction is described by a [ValueVisualizer](/Interaction/Interactables/Helpers/ValueDescriptor.md).

ExPresS XR comes with numerous predefined customizable Visualizers and Descriptors, so be sure to check them out before you create your own.
You will likely only need to create a new visulaizer as most common normalized range-values are already implemented and you can simply scale either the value or modify the values of the visualization.
It is also noteworthy, that most visualizers only implement their movement on certain axis for simplicity. This is done locally, so you can rotate your interactable, handle, pivot, ... to match your desired range of motion.

To implement a completely start by creating a ValueDescriptor and/or a ValueVisualizer, depending on your needs. Make sure to check out the respective documentation and that the classes are marked as `[System.Serializable]`.
Then create a new ValueInteractable by deriving from this class, passing a type for the value, a compatible ValueDescriptor and ValueVisualizer. Continue to implement the remaining logic in your class, visualizer and descriptor. Ideally you only need to implement the abstract functions the new descriptor, so that the actual new interactable class is empty.

*Note:* The class also implements the interface `IRangeInteractorInternal` which is solely needed so that the Inspector can call functions of the generic class.

## Variants

These variants are already implemented (located at *Assets/Scripts/Interaction/ValueRangeInteractables/...*):

- `Joystick : ValueRangeInteractable<CircularDescriptor, JoystickVisualizer, Vector2>`: Defines a joystick interactable.
- `KnobInteractable : ValueRangeInteractable<Float01Descriptor, TurnVisualizer, float>`: Defines a turnable (door-) knob interactable. It features an option for turning using the wrist/controller rotation and by rotating around the up-axis.  
For a more complex turing behavior see: https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples/blob/main/Assets/XRI_Examples/UI_3D/Scripts/XRKnob.cs
- `Lever : ValueRangeInteractable<Float01Descriptor, LeverVisualizer, float>`: Defines a lever interactable that rotates around back and forth (around the x-axis).
- `PullbackSlider : ValueRangeInteractable<Float01Descriptor, SliderVisualizer, float>`: Defines a slider interactable that automatically returns to it's' initial position after being released.
- `ScrewTurnInteractable : ValueRangeInteractable<Float01Descriptor, ScrewVisualizer, float>`: Defines a turn interactable that also translates up and down.
- `Slider : ValueRangeInteractable<Float01Descriptor, SliderVisualizer, float>`: Defines a slider interactable along the x-axis. Please avoid rotating the interactable!
- `Slider2D : ValueRangeInteractable<Vector2Descriptor, Slider2DVisualizer, Vector2>`: Defines a two dimensional slider interactable along the xy-plane.
- `Slider2DRound : ValueRangeInteractable<CircularDescriptor, Slider2DRoundVisualizer, Vector2>`: Defines a two dimensional slider interactable along the xy-plane with a circular shape.
- `Slider3D : ValueRangeInteractable<Vector3Descriptor, Slider3DVisualizer, Vector3>`: Defines a three dimensional slider interactable.
- `Slider3DRound : ValueRangeInteractable<SphereDescriptor, Slider3DSphereVisualizer, Vector3>`: Defines a three dimensional slider interactable with a spherical shape.
- `Slider3DDirection : ValueRangeInteractable<DirectionDescriptor, Slider3DSphereVisualizer, Vector3>`: Defines a round, three dimensional slider reflecting the direction of the handle.


## Members

### Public Properties

- `T _valueDescriptor`: Accessor for the current value of the ValueDescriptor.
- `U ValueVisualizer`: Describes how the value is displayed and modified during interactions.

### Editor Properties

- `bool _zeroValueOnRelease`: If true, the joystick will snap to the upright position on release. Default: true.
- `bool _requireDirectInteraction`: If only direct (i.e. grab) interactions are allowed. For this you'll need a child GameObject with a RigidBody with a collision.
- `AudioClip _snapSound`: Sound played when the interactable snaps to a position. Also acts as a default for minValueSound and maxValueSound if they are omitted.
- `AudioClip _minValueSound`: Sound played when the interactor snaps to the min value. If omitted, the snap sound will be played instead.
- `AudioClip _maxValueSound`: Sound played when the interactor snaps to the max value. If omitted the, snap sound will be played instead.
- `AudioClip _moveSound`: Sound played when the value is moved without snapping.
- `AudioSource _defaultAudioPlayer`: AudioPlayer used to play sounds that is used to play the provided AudioClips when the button is pressed or released.
- `IXRSelectInteractor _interactor`: The interactor currently selecting with the interactable. Is null if nothing selects this interactable.

### Public Methods

- `void ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase updatePhase)`: Updates the interactable and allowing to implement custom functionality by calling the UpdateValueWithGrab if it is being grabbed.
- `bool IsHoverableBy(IXRHoverInteractor interactor)`: Determines if the interactable can be hoverable by an IXRHoverInteractor.
- `bool IsSelectableBy(IXRSelectInteractor interactor)`: Determines if the interactable can be selected by an IXRHoverInteractor.
- `void OnDrawGizmosSelected()`: Calls the gizmo representation of the selected visualizer.
- `void InternalUpdateValue()`: Update value to allow editing from the editor.


### Protected Methods

- `OnEnable()`: Called when this component is enabled.
- `OnDisable()`: Called when this component is disabled.
- `void StartGrab(SelectEnterEventArgs args)`: Called when a grab starts.
- `void EndGrab(SelectExitEventArgs args)`: Called when a grab ends.
- `void AddValueDescriptorListeners()`: Adds listeners the ValueDescriptor events. Can be overwritten if your value range introduces more events.  
*Automatically called during OnEnable().*
- `void RemoveValueDescriptorListeners()`: Adds listeners the ValueDescriptor events. Can be overwritten if your value range introduces more events.  
*Automatically called during OnEnable().*
- `void EmitOnMaxValue(V v)`: Function wrapper to emit the OnMinValue-Event with the given value.  
Internally used to (dis-)connect the same events from the ValueDescriptor to make them more accessible.
- `void EmitOnSnapped(V v)`: Function wrapper to emit the OnSnapped-Event with the given value.  
Internally used to (dis-)connect the same events from the ValueDescriptor to make them more accessible.
- `void EmitOnValueChanged(V newV, V oldV)`: Function wrapper to emit the OnValueChanged-Events with the given values.  
Internally used to (dis-)connect the same events from the ValueDescriptor to make them more accessible.
- `void UpdateValueWithGrab()`: Automatically called when an interactor is trying to manipulate the interactor's value. Use this function update the interactor's Value based on your representation of the range.
- `void PlayMinValueSound()`: Plays the `minValueSound`, if assigned. If omitted, the snapSound is played.
- `void PlayMaxValueSound()`: Plays the `maxValueSound`, if assigned. If omitted, the snapSound is played.
- `void PlaySnapSound()`: Plays the `snapSound`, if assigned.
- `void PlayMoveSound()`: Plays the `moveSound`, if assigned.
- `void PlaySound(AudioClip clip, AudioSource player = null)`: Plays the provided clip with the provided AudioPlayer. If the player is null, the `_defaultAudioPlayer` will be used.


### Events

- `UnityEvent<V> OnMinValue`: Emitted when the current value is a minimal value of the range.
- `UnityEvent<V> OnMaxValue`: Emitted when the current value is a maximal value of for the range.
- `UnityEvent<V> OnSnapped`: Emitted every time the current value is snapped to a new position.
- `UnityEvent<V, V> OnValueChanged`: Emitted if the value changes dynamically (i.e. when the interactor is moved). The first value is the new, the second the old value.
- `UnityEvent<string> OnValueChangedString`: Emitted if the value changes dynamically (i.e. when the interactor is moved). Returns a string for easier use with labels.
- `UnityEvent<V> OnValueSelected`: Emitted when the interactable is released, returning the currently selected value.

