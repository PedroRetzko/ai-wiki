# Force Teleport

*class in ExPresSXR.Movement / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Script allowing the player to be properly teleported to a position with and without fade.
If no transform to teleport is provided, the player will be teleported to the world origin.

## Members

### Editor Properties

- `ExPresSXRRig _rig`: Rig to be teleported.
- `Transform _cameraTransform`: Position of the camera, to correct the rotation.
- `Transform _defaultTarget`: Default target for teleporting without having to provide a transform. If null, teleports the player to the world origin.

### Public Methods

- `void DefaultTeleportTo()`: Teleports the player to the default target without fade.
- `void DefaultTeleportToWithFade()`: Teleports the player to the default target with fade.
- `void TeleportTo(Transform target)`: Teleports the player to the target without fade.
- `void TeleportToWithFade(Transform target)`: Teleports the player to the target with fade.
- `void TeleportTo(Transform target, bool fade)`: Teleports the player to the target with optional fade.
- `void TeleportTo(Transform target, bool fade)`: Teleports the player to the given position and rotation with optional fade.
- `void CancelTeleport()`: Cancels a teleport. Only effective for teleports with fade.

## Events

- `UnityEvent OnForceTeleport`: Emitted if a teleport is requested. This will also be the moment a teleport without fade is performed.
- `UnityEvent OnFullyFaded`: Emitted once the player's vision is fully faded and the teleport with fade is happening.