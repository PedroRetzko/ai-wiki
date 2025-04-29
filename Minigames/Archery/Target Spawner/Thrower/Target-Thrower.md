# Target Thrower

*class in ExPresSXR.Minigames.Archery.TargetSpawner.Thrower / Extends ExPresSXR.Minigames.Archery.TargetSpawner.Line.TargetSpawnerBase*  
*Component added via Component Menu*

## Description

A spawner that spawns targets from a collection as pool object and shoots them up.

## Members

### Editor Properties

- `bool _autoStart`: Start automatically.
- `float _forceStrength`: Initial Force Strength applied to the targets. Default: `6.0f`
- `Transform _spawnLocation`: Spawn location of the targets.
- `ObjectPoolManager _objectPoolManager`: Reference to the object pool manager.
- `GameObject[] _objects`: Objects to be spawned.
- `bool _weightedRandom`: Use weighted random probabilities for selecting the next object to be spawned.
- `float[] _probabilities`: Probabilities for each object to be spawned. Should add up to 1.0f.
- `Timer _timer`: Timer to be used to repeatably spawn new targets.


### Public Methods

- `override void StartSpawning()`: Starts spawning new target(s).
- `override void StopSpawning()`: Stop spawning target(s).
- `override void CreateNewTarget()`: Creates a new target.