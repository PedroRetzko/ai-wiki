# LineSpawner

Class in [ExPresSXR.Minigames.Archery.TargetSpawner.Line](./expressxr.minigames.archery.targetspawner.line.md)

Inherits from [`TargetSpawnerBase`](./expressxr.minigames.archery.targetspawner.targetspawnerbase.md)

## Summary


A spawner that spawns a single target and moves it with a certain speed between two target positions.  
Despawning/Resets of the target happen based on collisions with an `ObjectCollisionDetector`.

Objects can either be only good or bad, while the selection can be randomized.
The selection of good and bad objects and visuals is also configurable and randomizable.


```csharp
public class LineSpawner : TargetSpawnerBase
```

## Methods

|Name|Description|
|:---|:---|
|[CreateNewTarget()](./expressxr.minigames.archery.targetspawner.line.linespawner.createnewtarget-1.md)|Creates a new target. Not switching directions.|
|[CreateNewTarget(bool)](./expressxr.minigames.archery.targetspawner.line.linespawner.createnewtarget-2.md)|Creates a new target, switching directions based on the parameter.|
|[SpawnNewTargetFromCollision(Collider)](./expressxr.minigames.archery.targetspawner.line.linespawner.spawnnewtargetfromcollision.md)|Creates a new target from a collision.|
|[StartSpawning()](./expressxr.minigames.archery.targetspawner.line.linespawner.startspawning.md)|Starts spawning new target(s).|
|[StopSpawning()](./expressxr.minigames.archery.targetspawner.line.linespawner.stopspawning.md)|Stop spawning target(s).|

## Properties

|Name|Description|
|:---|:---|
|[CurrentDirection](./expressxr.minigames.archery.targetspawner.line.linespawner.currentdirection.md)|Direction of the current target.|
|[CurrentSpawnAnchor](./expressxr.minigames.archery.targetspawner.line.linespawner.currentspawnanchor.md)|Where the current target was spawned at.|
|[CurrentTarget](./expressxr.minigames.archery.targetspawner.line.linespawner.currenttarget.md)|Reference to the current target on the line.|
|[IsCurrentlyLeftToRight](./expressxr.minigames.archery.targetspawner.line.linespawner.iscurrentlylefttoright.md)|Whether or not the current target moves from left to right or reversed.|
|[IsCurrentTargetBad](./expressxr.minigames.archery.targetspawner.line.linespawner.iscurrenttargetbad.md)|Whether or not the current target is bad or good.|

