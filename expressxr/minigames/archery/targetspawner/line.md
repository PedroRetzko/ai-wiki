# ExPresSXR.Minigames.Archery.TargetSpawner.Line Namespace

## Summary

Classes for the target line system of archery targets.


## Classes

|Name|Description|
|:---|:---|
|[LineSpawner](./expressxr.minigames.archery.targetspawner.line.linespawner.md)|A spawner that spawns a single target and moves it with a certain speed between two target positions.   Despawning/Resets of the target happen based on collisions with an `ObjectCollisionDetector`.  Objects can either be only good or bad, while the selection can be randomized. The selection of good and bad objects and visuals is also configurable and randomizable.|
|[LineTarget](./expressxr.minigames.archery.targetspawner.line.linetarget.md)|A target that is spawned by a `LineSpawner` allowing easier setup and access to its despawn collider.|
|[ObjectCollisionDetector](./expressxr.minigames.archery.targetspawner.line.objectcollisiondetector.md)|A proxy component that allows passing a collision to another object but only with a certain object.|
|[ObjectContinuousMove](./expressxr.minigames.archery.targetspawner.line.objectcontinuousmove.md)|Moves the position with a set speed and direction.|

