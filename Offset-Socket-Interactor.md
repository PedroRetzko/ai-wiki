# Offset Socket Interactor

*class in ExPresSXR.Interaction / Extends UnityEngine.XR.Interaction.Toolkit.XRGrabInteractable*
*GameObject instantiable via ExPresS XR/Offset Socket Interactor*

## Description

An extension of the `XRGrabInteractable` that allows grabbing interactables on the outside of their hitbox closest to the hand grabbing it.

## Inherited Members

### Protected Methods

- `void Awake()`: Adds an attach point and sets up the `XRGrabInteractable`. Can be overwritten, but calling `base.Awake()` is recommended to ensure correct behavior.
- `void OnSelectEntering(SelectEnterEventArgs args)`: Moves the attach point to the closest point of the interactor.  Can be overwritten, but calling `base.Awake()` is recommended to ensure correct behavior.
