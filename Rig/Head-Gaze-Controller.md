# Head Gaze Controller

*class in ExPresSXR.Rig / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Wraps an `XRRayInteractor` to be able to interact within the VR without controllers only by focusing the head's direction on an interactable object.  

It is recommended to only use UI and teleportation interactions with this controller as there is no way of physically interacting with or holding onto objects.

Interactions are performed by focusing the head on an interactable object for the duration of `timeToSelect`. During this time the `HeadGazeReticle` will be shown to give a visual indication of the existence and progress of an interaction.
To cancel or reset an active interaction the head can be moved which will also hide the reticle.

Unity's input system requires an input device to create a `InputAction` that can be interpreted as a select action for the `Action Base XR Origin`.
This is done via a "fake" InputDevice the "HeadGazeInputDevice" and the "HeadGazeSelect"-InputAction. For testing purposes, the InputAction also supports triggering it via the Mouse Forward/Button 4 and the enter key on your keyboard. For this to work you'll need to have your game focussed and a mouse/keyboard must be connected. So this option might not be available with your setup.

## Members

### Editor Properties

- `float _postInteractionCooldown`: The time in seconds that the reticle will not show after interacting. Only takes effect if reselect is enabled.
- `float _timeInteractionPrevented`: The time in seconds the reticle will not show after heavy head movement. The intensity-threshold can be set by changing the 'Head/Head Gaze Prevent Interaction'-Input-Mapping.
- `XRRayInteractor _rayInteractor`: A reference to the `XRRayInteractor` used to interact with everything.

### Public Properties

- `bool teleportationEnabled`: If enabled, teleportation can be performed with this component.
- `bool canReselect`: If enabled, interactions with the same target will be possible without needing to reselect the interactor.
- `float timeToSelect`: Time in seconds that an interactor must be focused to perform a select action.
- `HeadGazeReticle headGazeReticle`: A reference to the `HeadGazeReticle` used top show the progress of the interaction.
- `InputActionReference performInteractionReference`: A reference to the `InputAction` that is used to start an interaction.
- `InputActionReference preventInteractionReference`: A reference to the `InputAction` that is used to cancel an interaction.
