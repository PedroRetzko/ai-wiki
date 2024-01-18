# Hand Controller

*class in ExPresSXR.Rig / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

A wrapper for a set of configurable `ActionBasedController`s to provide an easy way for interaction with all components within the VR using controllers.

The controller features two modi: Teleportation- and Normal-Mode:

- The normal mode shows an `AutoHandModel` at the controllers with collision, allowing physical interaction with objects in the world. This can either be done by grabbing `GrabInteractable`s (pressing the trigger or gripping an Index Controller) or shoving them around, if they have a `RigidBody`-Component attached.
    During this mode interactions with the UI can be performed by pointing the controller towards a Canvas element (that is a valid Raycast target and it's Canvas has the proper components added).

- The Teleportation Mode is only available if `teleportationEnabled` is activated (usually via the `ExPresS XR Rig`) and can be entered per default by pushing the right controller's joystick forwards. In this mode an arc is drawn highlighting valid teleportation targets. When released on a valid target, the teleportation is performed. To cancel the teleportation mode a grab action can be performed.

During teleportation no other interaction can be performed.

The component also manages the appearance of the the in-game controller models by allowing the modifications of the `ActionBasesControllers` attached `AutoHandModel`s via `handModelMode`.

## Members

### Editor Properties

- `ActionBasedController _interactionController`: The `ActionBasedController` used for grab (and push) interactions.
- `ActionBasedController _teleportationController`: The `ActionBasedController` used for teleportations.
- `ActionBasedController _uiInteractionController`: The `ActionBasedController` used for UI interactions.
- `XRGrabInteractor _grabInteractor`: A reference to the Interaction Controller's `XRGrabInteractor` where interactables will be attached to.
- `InputAction _teleportModeActivationReference`: A reference to the `InputAction` used to activate teleport mode (default: push joystick forwards).
- `InputAction _teleportModeDeactivationReference`: A reference to the `InputAction` used to cancel teleport mode(default: pressing the trigger or gripping an Index Controller).

### Public Properties

- `HandModelMode handModelMode`: The `HandModelMode` for the `AutoHandModel` of the `ActionBasedController`.
- `bool interactionEnabled`: If enabled allows interaction, e.g. enables `_interactionController`.
- `bool teleportationEnabled`: If enabled allows activation of the teleport mode, e.g. enables `_teleportationController`.
- `bool gripDeactivatesTeleportation`: If enabled canceling of the interaction can be performed.

### Public Methods

- `void OnInteractionControllerSelectEntered(SelectEnterEventArgs args)`: Disables collisions with the `AutoHandModel` when selecting an object.
- `void OnInteractionControllerHoverExited(HoverExitEventArgs args)`: Enables collisions with the `AutoHandModel` after deselecting an object.
- `void SetIgnoreHandInteractableCollisions(BaseInteractionEventArgs args, bool collisionsEnabled)`: Can be used to to enable/disable collisions with the interaction controller's `AutoHandModel` to prevent collisions when holding an `XRGrabInteractable`.

### Events

- `UnityEvent OnTeleportActivate`: Emitted when the teleport mode is activated.
- `UnityEvent OnTeleportCancel`: Emitted when the teleport mode is deactivated.