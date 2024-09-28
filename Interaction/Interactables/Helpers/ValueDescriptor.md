# Value Descriptor

*abstract class in ExPresSXR.Interaction.Interactables / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable*  


## Description

An abstract class along with several implementation that describe a value that can be modified on a certain range.
It is mainly used to describe a (normalized) value modified by a [ValueRangeInteractable](/eisclimber/ExPresS-XR/wiki/Interactables/ValueRangeInteractable).
The actual display as well as (visually) scaling the range is done be the [ValueVisualizer](/eisclimber/ExPresS-XR/wiki/Interactables/Helpers/ValueVisualizer) associated with the interactable.

The descriptor's interface supports an option for snapping which needs to be implemented as desired.








You can create your own range by inheriting from <see cref="BaseValueDescriptor"/> (NOT <see cref="ValueDescriptor"/>!).
You'll need to implement the `ProcessNewValue()` function to handle and return new values as you like.
To define the bounds of your range also implement `IsMinValue()` and `IsMinValue()` to properly trigger the respective events.
Keep in mind, that a range may have multiple min/max values.
It is good practice to rotations you can overwrite the function `GetPivotPosition()`

In order to properly serialize and display the class, make sure to add a `[System.Serializable]`-attribute to the class.

The main Value 


An overview over the implemented behaviors can be found at the bottom of this page.



This class is the base implementation of a value range to define the behavior of interpolating a value.
This is currently used to hold the information needed for ExPresS XR#s ValueRangeInteractables, such as Levers, sliders, ...

You can create your own range by inheriting from <see cref="BaseValueDescriptor"/> (NOT <see cref="ValueDescriptor"/>!).
You'll need to implement the `ProcessNewValue()` function to handle and return new values as you like.
To define the bounds of your range also implement `IsMinValue()` and `IsMinValue()` to properly trigger the respective events.
Keep in mind, that a range may have multiple min/max values.
Make sure to add a `[System.Serializable]` attribute to your ValueDescriptor-class.

In case you want or to add attributes to your serialized value-field (like <see cref="Float01Range"/>)
you'll need to  inherit from <see cref="ValueDescriptor"/>. If you to that, you will need to implement the behavior
 of the `Value` property yourself, setting your value to the return value of `ProcessNewValue()` and calling `HandleValueChange()`
 with the **old** value. It is usually sufficient to call the 



## Members

### Public Properties


### Public Methods

