# ExPResS XR Grab Interactable

*class in ExPresSXR.Interaction / Extends ExPresSXR.Rig.XRGrabInteractable*  
*Component added via Component Menu*

## Description

Acts as a wrapper for allowing XRGrabInteractables to be scaled while being held and deny **only** grabbing.  

This will **not** scale the GameObject itself but all of it's children. Scaling will be linear and is only applied to the children using their initial scale.


## Members

### Editor Properties

- `bool _resetScaleInSockets`: If the interactable should reset its scale when selected by a socket or retain the current scale. Default: `true`
- `bool _scaleAllChildren`: If all children should be scaled or only those set as `scaledChildren` via the editor. Default: `true`

### Public Properties

- `float MinScaleFactor`: Minimal scale possible, negative values are considered unbound.Default: `1.0f`
- `float MaxScaleFactor`: Maximal scale possible, negative values are considered unbound. Default: `1.0f`
- `float ScaleRange`: *(Readonly)* Range of scaling. If either the min or max scale is unbound, infinity will be returned.
- `float ScaleSpeedOverride`: Override to the scale speed of the `ScalingRayInteractor` or `ScalingDirectInteractor`. It is recommended to change the scale speed in the interactors themselves and use this override sparingly! Default: `-1.0f`
- `bool ScaleAllChildren`: *(Readonly)* If all children should be scaled or only those set as `scaledChildren` via the editor.
- `Transform[] ScaledChildren`: Children affected by scaling. Setting this value during runtime will use the current scales as initial scale.
- `bool AllowGrab`: If false, denies interactions with ray and direct interactors. Can be used to enable interaction after a certain stage or disable it later. Default: `true`
- `float ScaleFactor`: The current scale to the children, relative to their initial scale.
- `Vector3[] InitialScales`: *(Readonly)* The initial scales of the object in `_scaledChildren`. Only available at runtime.
- `bool HasScaleSpeedOverride`: If the interactable has a speed scale override.

### Public Methods

- `override bool IsSelectableBy(IXRSelectInteractor interactor)`: Denies selection of direct and ray interactors if grabbing is not allowed, emitting the respective events.

### Protected Methods

- `void OnEnable()`: Performs general setup for the interactable, load the initial scales and connects the scale reset event.
- `void OnDisable()`: Performs general teardown for the interactable and disconnects the scale reset event.
- `override void OnSelectEntered(SelectEnterEventArgs args)`: Emits the OnGrabStarted-Event alongside performing the rest of the select enter.
- `override void OnSelectExited(SelectExitEventArgs args)`: Emits the OnGrabReleased-Event alongside performing the rest of the select exit.
- `void ResetScale()`: Resets the scale of all (scaled) children to `1.0f`.

### Events

- `UnityEvent OnGrabStarted`: Emitted when a grab is started.
- `UnityEvent OnGrabEnded`: Emitted when a grab is ended.
- `UnityEvent OnGrabAllowed`: Emitted when a grab is allowed.
- `UnityEvent OnGrabDenied`: Emitted when a grab is denied.
- `UnityEvent OnScaleReset`: Emitted when the scale of this interactable is reset.