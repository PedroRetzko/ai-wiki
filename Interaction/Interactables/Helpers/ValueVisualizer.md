# Value Visualizer

*abstract generic class in ExPresSXR.Interaction.ValueRangeInteractable*  


## Description

An **abstract** base class for selecting a value from  a specific range with the option to snap a value.
The value as well as the behavior is described by a [ValueDescriptor](/Interaction/Interactables/Helpers/ValueDescriptor.md) so that this class can be used with different types of ranges for creating sliders, levers, joysticks and more.
For creating a new range please refer to the documentation of the [ValueDescriptor](/Interaction/Interactables/Helpers/ValueDescriptor.md) where you will also find some predefined ranges.

The visualization but also manipulation through interaction is described by a [ValueVisualizer](/Interaction/Interactables/Helpers/ValueDescriptor.md).

ExPresS XR comes with numerous predefined customizable Visualizers and Descriptors, so be sure to check them out before you create your own.
You will likely only need to create a new Visualizer as most common range-values are already implemented. Before implementing a new interactable, keep in mind, that most visualizers only implement their movement on certain local axis for simplicity. As these are local, you can of course always rotate your interactable, handle, pivot, ... to match your desired range of motion.

To implement a completely start by creating a ValueDescriptor and/or a ValueVisualizer, depending on your needs. Make sure to check out the respective documentation and that the classes are marked as `[System.Serializable]`.
Then create a new ValueInteractable by deriving from this class, passing a type for the value, a compatible ValueDescriptor and ValueVisualizer. Continue to implement the remaining logic in your class, visualizer and descriptor. Ideally you only need to implement the abstract functions the new descriptor, so that the actual new interactable class is empty.

*Note:* The class also implements the interface `IRangeInteractorInternal` which is solely needed so that the Inspector can call functions of the generic class.

## Variants

These variants are already implemented (located in the respective interactor-class):

- `JoystickVisualizer : ValueVisualizer<Vector2>`: Defines the visualization for a joystick interactable.
- `TurnVisualizer : ValueVisualizer<float>`: Defines the visualization for a turnable (door-)knob interactable.
- `LeverVisualizer : ValueVisualizer<float>`: Defines the visualization for a lever interactable that rotates around back and forth (around the x-axis).
- `ScrewVisualizer : TurnVisualizer`: Defines the visualization for a turn interactable that also translates up and down.
- `SliderVisualizer : ValueVisualizer<float>`: Defines the visualization for a slider interactable along the x-axis.
- `Slider2DVisualizer : ValueVisualizer<Vector2>`: Defines the visualization for a two dimensional slider interactable along the xy-plane.
- `Slider2DRoundVisualizer : ValueVisualizer<Vector2>`: Defines the visualization for a two dimensional slider interactable along the xy-plane.
- `Slider3DVisualizer : ValueVisualizer<Vector3>`: Defines the visualization for a three dimensional slider interactable.
- `Slider3DSphereVisualizer : ValueVisualizer<Vector3>`: Defines the visualization for a three dimensional slider interactable with a spherical shape.


## Members

### Public Methods

- `abstract V GetVisualizedValue(IXRSelectInteractable interactable, IXRSelectInteractor interactor)`: Calculates a new value based on the constellation of a select interactable and the interactor.  
*Called by a <see cref="ValueRangeInteractable"/> automatically when updated with a grab.*
- `abstract void UpdateVisualization(V value, IXRSelectInteractable interactable);`: Updates the visualization based on the provided value.  
*Should be called in the setter of the Value. In classes derived from <see cref="BaseValueDescriptor"/> call this automatically.*
- `abstract void DrawGizmos(Transform atTransform, V value)`: Reflects the state of the interactor with Gizmos.  
*Called automatically by <see cref="ValueRangeInteractable"/>s in the `DrawGizmosSelected()`-function.*


### Protected Methods

- `virtual Vector3 GetInteractorPosition(IXRSelectInteractable interactable, IXRSelectInteractor interactor)`: Returns the position of the interactor.
- `virtual Vector3 GetInteractorLocalPosition(IXRSelectInteractable interactable, IXRSelectInteractor interactor)`: Returns the position of the interactor in the local space of the interactable.
- `virtual Vector3 GetInteractorForward(IXRSelectInteractable interactable, IXRSelectInteractor interactor)`: Returns the forward direction of the interactor.
- `virtual Vector3 GetInteractorDirection(IXRSelectInteractable interactable, IXRSelectInteractor interactor)`: The direction to the interactor. This value is **not** normalized.
- `virtual Vector3 GetPivotOffset(IXRSelectInteractable interactable)`: Returns the offset of the interactable's pivot for calculating the direction between interactor and interactable.
