# Scalable Grab Interactable

*class in ExPresSXR.Interaction / Extends ExPresSXR.Rig.XRGrabInteractable*  
*Component added via Component Menu*

## Description

Acts as a wrapper for allowing XRGrabInteractables to be scaled while being held.  

This will **not** scale the GameObject itself but all of it's children. Scaling will be applied to the children using their initial scale.


## Members

### Public Properties

- `float _minScale`: Minimal Scale to be possible.
- `float _maxScale`: MaximalScale to be possible.
- `float scaleFactor`: The current scale applied to the children.


### Public Methods

- `bool CanSetHighlighterScaleWithCollider()`: Can be checked if the SocketInteractor has a `SphereCollider`- or `BoxCollider`-Component, thus `useColliderSizeAsScale` can be set to true.
- `void SetHighlighterVisible(bool visible)`: Used to show or hide the `highlighterObject`. Can be overwritten to modify the behavior of when the highlighter is allowed to be shown.
