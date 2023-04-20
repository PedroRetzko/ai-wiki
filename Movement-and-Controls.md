# Movement and Controls

This document describes the default controls for interaction and movement in VR.
The input mapping can be edited via the asset at: "Assets/Settings/Input Mappings/XRI Default Input Actions.inputactions"

## Movement Preset

The rig provides the following presets for movement:

- None: No movement despite room scale (movement in the real world).
- Teleport: Teleport with Snap Turn on both controllers.
- Joystick: Emulates gamepad movement: Rotate the with the right controller, move with the left.
- JoystickInverse: Same as 'Joystick' but left and right controller are exchanged.
- JoystickNoTurn: Both controllers can be used for movement. No turning.
- GrabWorldMotion: The world can be grabbed and pulled with any single hand towards the player.
- GrabWorldManipulation: Like 'GrabWorldMotion'. But grabbing with both hand lets users scale and rotate the world.
- Custom: Can be used for creating custom movement if no other preset is applicable.


## Controller

Controls for interaction and movement using a headset **with** controllers.

### Interaction

Can be enabled on both controllers via the `ExPresS XR Rig`.

- Select: Press the trigger button while the controller is near a selectable `XR Interactable`. For Valve Index this can also be done by gripping (e.g. closing the hand) the controller.

### UI Interaction

Can be enabled on both controllers via the `ExPresS XR Rig`.

- Select: Press the trigger button while pointing the controller towards a selectable UI element.

### Teleportation

Can be enabled on both controllers via the `ExPresS XR Rig`.

- Enter Teleportation Mode: Push joystick forwards and hold it away from the center until ready to teleport.
- Cancel Teleportation Mode: *Must be enabled in `HandController`*. When in Teleportation Mode, press the trigger (or grip the controller for Valve Index) to cancel the teleportation.
- Change Looking Direction After Teleportation: When in Teleportation Mode, turning the joystick will change the orientation after being teleported to match the direction of the joystick when released.
- Select Teleportation: When in Teleportation Mode and hovering on an valid target, release the joystick to teleport.

### Snap Turn

Active for left controller when enabled via the `ExPresS XR Rig`.

- Snap Turn Left (45 Degrees): Move the joystick to the left.
- Snap Turn Right (45 Degrees): Move the joystick to the right.
- Snap Turn (180 Degrees): Move the joystick to the back.

### Continuous Move

Active for right controller when enabled via the `ExPresS XR Rig`.

- Move: Hold the joystick in the direction you want to move.

### Continuous Turn

Active for left controller when enabled via the `ExPresS XR Rig`.

- Continuous Turn Left: Hold the joystick to the left.
- Continuous Turn Right: Hold the joystick to the right.

## Head Gaze

Controls for interaction and movement using a headset **without** controllers or a smartphone.

### (UI-)Interaction and Teleportation

- Select Action: Hold your head steady on a valid target. After the circle `HeadGazeReticle` is full, the select action will be performed. If enabled, keeping the head still will continuously trigger new selects.
- Cancel Select Action: Move your head while the `HeadGazeReticle` is active or target a new interactor.

In order for interactions to work the mouse must be registered in the window. **Be sure to click into the (Unity-Editor-)Window if interactions/teleportation are not being executed.**  
