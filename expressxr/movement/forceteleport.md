# ForceTeleport

Class in [ExPresSXR.Movement](./expressxr.movement.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Forces a manual teleportation.


```csharp
public class ForceTeleport : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnForceTeleport](./expressxr.movement.forceteleport.onforceteleport.md)|Emitted if a teleport is requested. This will also be the moment a teleport without fade is performed.|
|[OnFullyFaded](./expressxr.movement.forceteleport.onfullyfaded.md)|Emitted once the player's vision is fully faded and the teleport with fade is happening.|

## Methods

|Name|Description|
|:---|:---|
|[CancelTeleport()](./expressxr.movement.forceteleport.cancelteleport.md)|Cancels a teleport. Only effective for teleports with fade.|
|[DefaultTeleportTo()](./expressxr.movement.forceteleport.defaultteleportto.md)|Teleports the player to the default target without fade.|
|[DefaultTeleportToWithFade()](./expressxr.movement.forceteleport.defaultteleporttowithfade.md)|Teleports the player to the default target with fade.|
|[TeleportTo(Transform,bool)](./expressxr.movement.forceteleport.teleportto-2.md)|Teleports the player to the target with optional fade.|
|[TeleportTo(Transform)](./expressxr.movement.forceteleport.teleportto-1.md)|Teleports the player to the target without fade.|
|[TeleportTo(Vector3,Quaternion,bool)](./expressxr.movement.forceteleport.teleportto-3.md)|Teleports the player to the given position and rotation with optional fade.|
|[TeleportToWithFade(Transform)](./expressxr.movement.forceteleport.teleporttowithfade.md)|Teleports the player to the target with fade.|

