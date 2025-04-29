# Object Submit Socket Interactor

*class in ExPresSXR.Interaction / Extends class in ExPresSXR.Interaction.ObjectCheckSocketInteractor*  
*GameObject instantiable via ExPresS XR/Object Submit Socket Interactor*

## Description

An Expansion of the `ObjectCheckSocketInteractor` allowing submission of a single object, optionally disabling both the socket and submitted interactable.

The submission can be tested using "DEBUG Emit Submit Event" in the context menu for the component.

## Members

### Editor Properties

### Public Properties

- `bool _disableOnSelect`: Disable this socket and the interactable if possible on submission.

### Events

- `UnityEvent OnSubmitted`: Emitted once an object has been submitted.
