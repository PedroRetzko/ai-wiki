# MovementOptions

Enum in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `System.Enum`

## Summary


Options for configuring optional movement features. 


```csharp
public enum MovementOptions
{
    Nothing = 0,
    TeleportChooseForward = 1 << 0,
    TeleportCancelPossible = 1 << 1,
    TeleportDuringNearInteraction = 1 << 2,
    Gravity = 1 << 3,
    Jump = 1 << 4,
    Climb = 1 << 5,
    ClimbTeleport = 1 << 6
}
```

## Members

|Name|Description|
|:---|:---|
|[Climb](./expressxr.rig.movementoptions.climb.md)|Players can climb using special `ClimbInteractables`.|
|[ClimbTeleport](./expressxr.rig.movementoptions.climbteleport.md)|Players can skip the last part of a climb using a controller button and special `ClimbInteractables`s.|
|[Gravity](./expressxr.rig.movementoptions.gravity.md)|Apply gravity to the player.|
|[Jump](./expressxr.rig.movementoptions.jump.md)|Players can jump using a controller button.|
|[Nothing](./expressxr.rig.movementoptions.nothing.md)|No additional movement options are enabled.|
|[TeleportCancelPossible](./expressxr.rig.movementoptions.teleportcancelpossible.md)|Grabbing the grip allows cancelling teleportation.|
|[TeleportChooseForward](./expressxr.rig.movementoptions.teleportchooseforward.md)|Rotating the joystick in teleport mode allows changing the facing direction.|
|[TeleportDuringNearInteraction](./expressxr.rig.movementoptions.teleportduringnearinteraction.md)|Teleportation is allowed while holding an object in the same hand.|

