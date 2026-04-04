# PlayerRigidForce

Class in [ExPresSXR.Movement](./expressxr.movement.md)

Inherits from [`PlayerForceBase`](./expressxr.movement.playerforcebase.md)

## Summary


Applies a impulses on the player while still allowing teleportation, climbing, other movement. The applied impulse will be reduced over time.


```csharp
public class PlayerRigidForce : PlayerForceBase
```

## Methods

|Name|Description|
|:---|:---|
|[ApplyHorizontalImpulse(Vector3)](./expressxr.movement.playerrigidforce.applyhorizontalimpulse.md)|Applies a horizontal impulse, ignoring vertical forces.|
|[ApplyImpulse(Vector3)](./expressxr.movement.playerrigidforce.applyimpulse.md)|Applies a horizontal impulse.|
|[ApplyImpulseUpperHalfSphere(Vector3)](./expressxr.movement.playerrigidforce.applyimpulseupperhalfsphere.md)|Applies a horizontal impulse, ignoring vertical forces if it is negative.|
|[ApplyTestImpulse()](./expressxr.movement.playerrigidforce.applytestimpulse.md)|Applies a test horizontal impulse.|

## Properties

|Name|Description|
|:---|:---|
|[ApplyForce](./expressxr.movement.playerrigidforce.applyforce.md)|Whether or not the force should be applied.|

