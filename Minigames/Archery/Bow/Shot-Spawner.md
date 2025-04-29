# Shot Spawner

*class in ExPresSXR.Minigames.Archery.Bow / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Component that creates and shoots a prefab that implements the interfaces IShootable and IPoolObject.

## Members

### Public Properties

- `float PullStrength`:*(Readonly)* Current pull strength. For debugging.

### Editor Properties

- `float _speed`: Maximum force to applied to the arrow when being shot. Default: `20.0f`
- `GameObject _arrowShotPrefab`: Arrow to be spawned and shot.
- `ObjectPoolManager _objectPoolManager`: Reference to the object pool manager.
- `AudioClip _releaseStringSound`: Release string sound.
- `float _releaseSoundVolume`: Volume of the release sound. Default: `0.3f`
- `AudioSource _audioSource`: AudioSource used to play the release sound.

### Public Methods

- `void ReleaseArrow(float pullStrength)`: Spawns and shoots the arrow.

## Events

- `UnityEvent<float> OnStringReleased`: Emitted when the string is released.