# Hand Controller Manager

*class in ExPresSXR.Rig / Extends ExPresSXR.Rig.ControllerManagerBase*  
*Component added via Component Menu*

## Description

Orchestrates the movement and interactions that can be executed with one hand. In practice this component should be configured via the [[ExPresS XR Rig]].  
It can be chosen between mutliple behaviors. These might have overlapping control schemes so some will be automatically disabled.  
This results in the following ranking (higher number = lowest priority):

1. Smooth Move
2. Smooth Turn
3. Teleportation & Snap Turn

Grab Movement is also supported but does not clash with the controls.


*Note:* This replaces and enhances the functionality of the obsolete [[Hand Controller]].


## Members

### Public Properties

- `bool teleportationEnabled`: Wether or not teleportation is enabled.
- `bool teleportCancelEnabled`: Wether or not teleportation can be canceled with the configured InputAction (usually the Grab-Input).
- `bool teleportationEnabled`: Wether or not the forwards direction after teleporting can be choosen when rotating the joystick. The TeleportationsAreas must have `matchDirectionalInput` enabled for it to work.
- `bool smoothMoveEnabled`: Wether or not smooth movement (with the joystick) is enabled. Overrides SmoothTurn and Teleportation.
- `bool smoothTurnEnabled`: Wether or not smooth turn (with the joystick) is enabled. Overrides Teleportation.
- `bool snapTurnEnabled`: Wether or not snap turn (with the joystick) is enabled. The turn amount can be configured in the SnapTurn-Provider of the LocomotionSystem (default is 45 degrees). 
- `bool grabMoveEnabled`: Wether or not (single hand) grab movement for this hand. 
- `bool directInteractionEnabled`: Wether or not direct interaction (i.e. grabbing) is enabled.
- `bool pokeInteractionEnabled`: Wether or not poke interaction is enabled.
- `bool rayInteractionEnabled`: Wether or not ray interaction is enabled.
- `bool rayAnchorControlEnabled`: Wether or not ray achor control (i.e. using the joystick to rotate/move the grabbed objects) is enabled.
- `bool uiRayInteractionEnabled`: Wether or not the ray can also interact with UI.
- `bool uiPokeInteractionEnabled`: Wether or not poking can be used with UI.
- `bool showPokeReticle`: Wether or not the poke reticle (all Renderer-Components in the children of the PokeInteractor) is shown.
- `HandModelMode handModelMode`: How the Hand Model is displayed.
- `bool handModelCollisions`: Wether or not the hand models have collisions to push objects. They are disabled when hovering an object. Does not affect collisions when teleporting, these are always disabled. (Change the TeleportInteractors AutoHandModel to the one with collision to enable them).
- `float afterGrabWaitDuration`: Duration in seconds for which the hand collisions are disabled after grabbing an object to allow it to be thrown. If set to `0.0f` hand model collisions will be turned on immediately. Default value: `0.3f`.

### Public Methods

- `bool CanSetHighlighterScaleWithCollider()`: Can be checked if the SocketInteractor has a `SphereCollider`- or `BoxCollider`-Component, thus `useColliderSizeAsScale` can be set to true.
- `void SetHighlighterVisible(bool visible)`: Used to show or hide the `highlighterObject`. Can be overwritten to modify the behavior of when the highlighter is allowed to be shown.

### Public Methods

- `void EditorRevalidate()`: Used internally. Allows the custom editor to apply/reflect the changes outside `OnValidate()` -> Prevents warnings/Errors