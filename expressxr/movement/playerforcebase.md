# PlayerForceBase

Class in [ExPresSXR.Movement](./expressxr.movement.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A base class that can be used to apply a force on the player, while providing an solution for the use with teleportation movement.
Derived classes must implement the movement itself by calling `_characterController.Move()` during `Update()`
but only apply the force only `_forceTemporarilyDisabled`


```csharp
public abstract class PlayerForceBase : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[ClearVelocity()](./expressxr.movement.playerforcebase.clearvelocity.md)|Sets the current velocity to (0, 0, 0).|

## Properties

|Name|Description|
|:---|:---|
|[CurrentVelocity](./expressxr.movement.playerforcebase.currentvelocity.md)|The current velocity applied.|

