# Arrow

*class in ExPresSXR.Minigames.Archery.Arrow / Extends UnityEngine.MonoBehaviour / Implements IShootable, IPoolObject*  
*Component added via Component Menu*

## Description

Implements an arrow that can be shot, pooled and sticks on impact.  
For a nice arch when shooting an arrow it is recommended to add two rigid bodies to the GameObject. One at the feathered end and one at the tip.  
To detect hits, a [HitDetector](Hit-Detector) is needed.

## Members

### Editor Properties

- `GameObject _arrowStickingPrefab`: Prefab spawned when the arrow hits a target.
- `AudioClip _targetHitSound`: Sound played when hitting a target.
- `AudioClip _nonTargetHitSound`: Sound played when hitting objects that are not targets.
- `bool _destroyOnTargetHit`: Return the arrow to its pool if it hits a target. Default: `true`
- `bool _destroyOnNonTargetHit`: Return the arrow to its pool if it hits a non-target.
- `ObjectPoolManager _objectPoolManager`: Reference to the object pool manager.
- `Rigidbody _baseRb`: Rigidbody of the arrows base/shaft where the initial force is applied.
- `Rigidbody _tipRb`: Rigidbody of the arrows tip.
- `HitDetector _arrowTip`: Tip of the arrow used to detect collisions of the tip only.
- `AudioSource _audioSource`: Audio source used to play the hit sounds.

### Public Methods

- `void Shoot(Vector3 force)`: Handles being shot in a direction.
- `void HandlePoolRetrieved()`: Gets automatically executed when the object is retrieved from a pool.
- `void HandlePoolReturned()`: Gets automatically executed when the object is returned to a pool.

## Events

- `UnityEvent<Target> OnTargetHit`: Emitted when the arrow hits a target.
- `UnityEvent<GameObject> OnNonTargetHit`: Emitted when the arrow hits not a target.