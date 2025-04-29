# Line Spawner

*class in ExPresSXR.Minigames.Archery.TargetSpawner.Line / Extends ExPresSXR.Minigames.Archery.TargetSpawner.Line.TargetSpawnerBase*  
*Component added via Component Menu*

## Description

A spawner that spawns a single target and moves it with a certain speed between two target positions.  
Despawning/Resets of the target happen based on collisions with an [ObjectCollisionDetector](Object-Collision-Detector).

Objects can either be only good or bad, while the selection can be randomized.
The selection of good and bad objects and visuals is also configurable and randomizable.

## Members

### Public Properties

- `GameObject CurrentTarget`: Reference to the current target on the line.
- `bool IsCurrentlyLeftToRight`: Wether or not the current target moves from left to right or reversed.
- `Vector3 CurrentDirection`: Direction of the current target.
- `bool IsCurrentTargetBad`: Whether or not the current target is bad or good.
- `Transform CurrentSpawnAnchor`: Where the current target was spawned at.


### Editor Properties

- `GameObject _targetPrefab`: Reference to the target prefab to be spawned.
- `bool _autoStart`: Start automatically.
- `float _speed`: Moving speed of the targets.
- `bool _leftToRight`: Start from right to left or the other way around (depends on your setup of the variables!).
- `bool _alternateDirections`: Alternates the movement direction of each new target spawned.
- `bool _generateBadTargets`: Check to allow generation of bad targets.
- `bool[] _weightedTargets`: Whether or not the object at this index is bad (true) or not.
- `float[] _weightedBadGoodProbabilities`: Probabilities for the good and bad targets. Should add up to 1.0f.
- `Sprite[] _goodImages`: Probabilities for the good and bad targets. Should add up to 1.0f.
- `float[] _goodImagesProbabilities`: Probabilities for which good target image to chose. Should add up to 1.0f.
- `Sprite[] _badImages`: Images for bad Target.
- `float[] _badImagesProbabilities`: Probabilities for which bad target image to chose. Should add up to 1.0f.
- `ObjectCollisionDetector _leftPost`: Reference to the left end (=ObjectCollisionDetector) of the line.
- `Transform _leftSpawnAnchor`: Reference to the left spawn for the target.
- `ObjectCollisionDetector _rightPost`: Reference to the right end (=ObjectCollisionDetector) of the line.
- `Transform _rightSpawnAnchor`: Reference to the right spawn for the target.


### Public Methods

- `override void StartSpawning()`: Starts spawning new target(s).
- `override void StopSpawning()`: Stop spawning target(s).
- `override void CreateNewTarget()`: Creates a new target. Not switching directions.
- `void CreateNewTarget(bool switchDirections)`: Creates a new target, switching directions based on the parameter.
- `void SpawnNewTargetFromCollision(Collider other)`: Creates a new target from a collision.

### Protected Methods

- `void Start()`: Sets up the line and starts it automatically, if enabled.
- `virtual GameObject InstantiateTarget(Transform anchor)`: Instantiates and prepares a new target.