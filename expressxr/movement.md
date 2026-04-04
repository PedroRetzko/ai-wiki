# ExPresSXR.Movement Namespace

## Summary

Classes for player movement.


## Classes

|Name|Description|
|:---|:---|
|[AverageVelocity](./expressxr.movement.averagevelocity.md)|Allows calculating the average velocity of an object over time.|
|[ForceTeleport](./expressxr.movement.forceteleport.md)|Forces a manual teleportation.|
|[MapPoint](./expressxr.movement.mappoint.md)|A target for a MapPointManager-Setup().|
|[MapPointManager](./expressxr.movement.mappointmanager.md)|Maintains a set to teleportation targets that are only visible when in teleport mode.|
|[PlayerDetector](./expressxr.movement.playerdetector.md)|Detects the player's CharacterController when entering. Be aware that without proper centering of the play area, the CharacterController can be shifted an not at the origin.|
|[PlayerForceBase](./expressxr.movement.playerforcebase.md)|A base class that can be used to apply a force on the player, while providing an solution for the use with teleportation movement. Derived classes must implement the movement itself by calling `_characterController.Move()` during `Update()` but only apply the force only `_forceTemporarilyDisabled`|
|[PlayerRigidForce](./expressxr.movement.playerrigidforce.md)|Applies a impulses on the player while still allowing teleportation, climbing, other movement. The applied impulse will be reduced over time.|

