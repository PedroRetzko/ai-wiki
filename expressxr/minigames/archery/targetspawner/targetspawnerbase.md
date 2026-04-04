# TargetSpawnerBase

Class in [ExPresSXR.Minigames.Archery.TargetSpawner](./expressxr.minigames.archery.targetspawner.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Abstract class representing a spawner for the archery game logic providing an interface for spawning and passing the ScoreManagers to the spawned targets.


```csharp
public abstract class TargetSpawnerBase : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[AddScoreManager(ScoreManager)](./expressxr.minigames.archery.targetspawner.targetspawnerbase.addscoremanager.md)|Adds another score manager. There can be multiple, but duplicates will be filtered.|
|[CreateNewTarget()](./expressxr.minigames.archery.targetspawner.targetspawnerbase.createnewtarget.md)|Creates a new target.|
|[RemoveScoreManager(ScoreManager)](./expressxr.minigames.archery.targetspawner.targetspawnerbase.removescoremanager.md)|Removes a score manager.|
|[StartSpawning()](./expressxr.minigames.archery.targetspawner.targetspawnerbase.startspawning.md)|Starts spawning new target(s).|
|[StopSpawning()](./expressxr.minigames.archery.targetspawner.targetspawnerbase.stopspawning.md)|Stops spawning target(s).|

