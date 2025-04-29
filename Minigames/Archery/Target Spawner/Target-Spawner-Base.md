# Target Proxy

*class in ExPresSXR.Minigames.Archery.TargetSpawner / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Abstract class representing a spawner for the archery game logic providing an interface for spawning and passing the ScoreManagers to the spawned targets.

## Members


### Editor Properties

- `HashSet<ScoreManager> _scoreManagers`: A unique set of ScoreManagers that get registered with new targets. These will be combined with the GlobalScoreManagers automatically.

### Public Methods

- `abstract void StartSpawning()`: Starts spawning new target(s).
- `abstract void StopSpawning()`: Stops spawning target(s).
- `abstract void CreateNewTarget()`: Creates a new target.
- `virtual void AddScoreManager(ScoreManager scoreManager)`: Adds another score manager. There can be multiple, but duplicates will be filtered.
- `virtual void RemoveScoreManager(ScoreManager scoreManager)`: Removes a score manager.

### Protected Methods

- `virtual ScoreManager[] GetAllScoreManagers()`: Returns an array of the ScoreManagers of this Spawner combined with the global ScoreManagers.
- `virtual Target FindTargetComponentFromCollision(Collision collision)`: Tries to find a Target-Component from a collision, also taking TargetProxies into account.
- `virtual Target FindTargetComponent(GameObject go)`: Tries to find a Target-Component from a GameObject, also taking TargetProxies into account.
