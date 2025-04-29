# Target

*class in ExPresSXR.Minigames.Archery.TargetSpawner / Extends UnityEngine.MonoBehaviour / Implements IPoolObject*  
*Component added via Component Menu*

## Description

A base class for an archery target supporting pooling, being hit and scoring.

## Members


### Public Properties

- `Transform ArrowAttach`: *(Readonly)* Transform  used to attach arrows to. All children will be removed when this target is returned to a pool. Defaults to itt's own transform if none is provided.
- `ScoreManager[] ScoreManagers`: Score Managers that will be notified upon hitting this target.

### Protected Properties

- `bool _goodTarget`: If the target is considered good or bad.
- `int _points`: Point the target grants on hit. Default: `1`
- `bool _returnArrowsSticking`: Whether arrows sticking in the target should try to be returned to the pool or if they should be destroyed. Default: `true`
- `ObjectPoolManager _objectPoolManager`: Reference to the object pool manager.
- `AudioClip _hitSound`: Hit sound to be played on collision.
- `AudioSource _audioSource`: AudioSource to play the hit sound.
- `Rigidbody _rb`: Optional rigidbody associated with this target.

### Public Methods

- `virtual void Hit()`: Called when the target is hit.
- `virtual void ApplyForce(Vector3 force)`: Impulse force to be applied to the target.
- `virtual void HandlePoolRetrieved()`: Gets automatically executed when the object is retrieved from a pool.
- `virtual void HandlePoolReturned()`: Gets automatically executed when the object is returned to a pool.

### Protected Methods

- `virtual void OnEnable()`: Tries finding a rigidbody and a ObjectPoolManager.
- `virtual void NotifyScoreManagers()`: Notifies the configured score managers about this target being hit. Called automatically.
- `virtual void RemoveArrowsSticking()`: Tries to find any attached pool objects, returning them to the pool.
- `virtual void ZeroForces()`: Clears the forces of the rigidbody for resetting the target.

## Events

- `UnityEvent<int, bool> OnHit`: Emitted on hit with the points of this target and if it was good or bad.