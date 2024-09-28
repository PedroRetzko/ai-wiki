# Value Visualizer

*abstract generic class in ExPresSXR.Interaction.Interactables / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable / implements IRangeInteractorInternal*  


## Description

An abstract interactable base class for selecting a value from  a specific range with the option to snap a value.
The value as well as the behavior is described by a [ValueDescriptor](/eisclimber/ExPresS-XR/wiki/Interactables/Helpers/ValueDescriptor) so that this class can be used with different types of ranges for creating sliders, levers, joysticks and more.
For creating a new range please refer to the documentation of the [ValueDescriptor](/eisclimber/ExPresS-XR/wiki/Interactables/Helpers/ValueDescriptor) where you will also find some predefined ranges.

The visualization but also manipulation through interaction is described by a [ValueVisualizer](/eisclimber/ExPresS-XR/wiki/Interactables/Helpers/ValueDescriptor).

ExPresS XR comes with numerous predefined customizable Visualizers and Descriptors, so be sure to check them out before you create your own.
You will likely only need to create a new Visulaizer as most common range-values are already implemented. Before implementing a new interactable, keep in mind, that most visualizers only implement their movement on certain local axis for simplicity. As these are local, you can of course always rotate your interactable, handle, pivot, ... to match your desired range of motion.

To implement a completely start by creating a ValueDescriptor and/or a ValueVisualizer, depending on your needs. Make sure to check out the respective documentation and that the classes are marked as `[System.Serializable]`.
Then create a new ValueInteractable by deriving from this class, passing a type for the value, a compatible ValueDescriptor and ValueVisualizer. Continue to implement the remaining logic in your class, visualizer and descriptor. Ideally you only need to implement the abstract functions the new descriptor, so that the actual new interactable class is empty.

*Note:* The class also implements the interface `IRangeInteractorInternal` which is solely needed so that the Inspector can call functions of the generic class.

## Members

### Public Properties


### Public Methods
