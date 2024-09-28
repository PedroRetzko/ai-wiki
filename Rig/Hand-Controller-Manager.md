# Hand Controller Manager

*class in ExPresSXR.Rig / Extends ExPresSXR.Rig.ControllerManagerBase*  
*Component added via Component Menu*

## Description

Orchestrates the movement and interactions that can be executed with one hand. In practice this component should be configured via the [ExPresS XR Rig](/eisclimber/ExPresS-XR/wiki/ExPresS-XR-Rig).  
It can be chosen between multiple behaviors. These might have overlapping control schemes so some will be automatically disabled.  
This results in the following ranking (higher number = lowest priority):

1. Smooth Move
2. Smooth Turn
3. Teleportation & Snap Turn

Grab Movement is also supported but does not conflict with other controls.


*Note:* This replaces and enhances the functionality of the deprecated and removed `Hand Controller`-Component.


## Members

### Public Properties

- `bool teleportationEnabled`: Whether or not teleportation is enabled.
- `bool teleportCancelEnabled`: Whether or not teleportation can be canceled with the configured InputAction (usually the Grab-Input).
- `bool teleportationEnabled`: Whether or not the forwards direction after teleporting can be chosen when rotating the joystick. The TeleportationAreas must have `matchDirectionalInput` enabled for it to work.
- `bool smoothMoveEnabled`: Whether or not smooth movement (with the joystick) is enabled. Overrides SmoothTurn and Teleportation.
- `bool smoothTurnEnabled`: Whether or not smooth turn (with the joystick) is enabled. Overrides Teleportation.
- `bool snapTurnEnabled`: Whether or not snap turn (with the joystick) is enabled. The turn amount in degrees can be configured in the SnapTurn-Provider of the LocomotionSystem.
- `bool grabMoveEnabled`: Whether or not (single hand) grab movement for this hand. 
- `bool directInteractionEnabled`: Whether or not direct interaction (i.e. grabbing) is enabled.
- `bool pokeInteractionEnabled`: Whether or not poke interaction is enabled.
- `bool rayInteractionEnabled`: Whether or not ray interaction is enabled.
- `bool rayAnchorControlEnabled`: Whether or not ray anchor control (i.e. using the joystick to rotate/move the grabbed objects) is enabled.
- `bool uiRayInteractionEnabled`: Whether or not the ray can also interact with UI.
- `bool uiPokeInteractionEnabled`: Whether or not poking can be used with UI.
- `bool showPokeReticle`: Whether or not the poke reticle (i.e. all Renderer-Components in the children of the PokeInteractor) is shown.
- `bool scaleGrabbedObjects`: Enables scaling grabbed objects by pushing the joystick back and forward. Requires Scaling[Direct/Ray]Interactors and AnchorControl to be enabled on the Ray.
- `float afterGrabWaitDuration`: Duration in seconds for which the hand collisions are disabled after grabbing an object to allow it to be thrown. If set to `0.0f` hand model collisions will be turned on immediately. Default: `0.3f`
- `HandModelMode handModelMode`: How the Hand Model is displayed.
- `bool handModelCollisions`: Whether or not the hand models have collisions to push objects. They are disabled when hovering an object. Does not affect collisions when teleporting, these are always disabled.  
*Attention!:* Change the TeleportInteractors AutoHandModel to the one with collision to enable them.


### Public Methods

- `bool CanSetHighlighterScaleWithCollider()`: Can be checked if the SocketInteractor has a `SphereCollider`- or `BoxCollider`-Component, thus `useColliderSizeAsScale` can be set to true.
- `void SetHighlighterVisible(bool visible)`: Used to show or hide the `highlighterObject`. Can be overwritten to modify the behavior of when the highlighter is allowed to be shown.

### Public Methods

- `void EditorRevalidate()`: Used internally. Allows the custom editor to apply/reflect the changes outside `OnValidate()` -> Prevents warnings/Errors

### Protected Methods

- `void OnEnable`: Connects additional events.
- `void OnEnable`: Removes connected additional events.
- `void OnStartTeleport(InputAction.CallbackContext context)`: Expands the base function by disabling AutoHand-Collisions during teleport.
- `void OnCancelTeleport(InputAction.CallbackContext context)`: Expands the base function by enabling AutoHand-Collisions after teleport.
- `void UpdateLocomotionActions()`: Manages which InputActions are available. This is slightly different to how the base function handles it.