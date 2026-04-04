# MovementPreset

Enum in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `System.Enum`

## Summary


Preset for common movement types of the rig.


```csharp
public enum MovementPreset
{
    None,
    Teleport,
    Joystick,
    JoystickNoTurn,
    GrabWorldMotion,
    GrabWorldManipulation,
    Custom
}
```

## Members

|Name|Description|
|:---|:---|
|[Custom](./expressxr.rig.movementpreset.custom.md)|Allows custom movement configuration. No movement will be applied.|
|[GrabWorldManipulation](./expressxr.rig.movementpreset.grabworldmanipulation.md)|Similar to GrabWorldMotion but with scaling when using two hands.|
|[GrabWorldMotion](./expressxr.rig.movementpreset.grabworldmotion.md)|Grabbing the air and pulling yourself in a direction.|
|[Joystick](./expressxr.rig.movementpreset.joystick.md)|Continuous movement using Joysticks with turning.|
|[JoystickNoTurn](./expressxr.rig.movementpreset.joysticknoturn.md)|Continuous movement using Joysticks but without turning.|
|[None](./expressxr.rig.movementpreset.none.md)|Movement is disabled.|
|[Teleport](./expressxr.rig.movementpreset.teleport.md)|Teleportation movement.|

