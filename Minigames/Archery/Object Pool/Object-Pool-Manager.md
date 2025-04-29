# Object Pool Manager

*class in ExPresSXR.Minigames.Archery.ObjectPool / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Allows the use of simple Object Pooling. This will create object instance if necessary. When an object is not needed it get returned to the pool and deactivated instead of destroyed. When there are unused objects in the pool, this object is returned insrtead of creating a completely new instance, saving time and resources.  
Pooled Objects should ideally be a prefab and implement the `IPooledObject` interface to allow resetting certain components of the object like forces of rigidbodies. Position, rotation, parent transform and active status are reset automatically.  

You can register a default pool manager to be globally accessible, by checking the option in its inspector. You should avoid setting multiple as default since they might interfere, messing up object return and retrieval.  
If none is set, but you try to access it, a new one gets created.
The actual use of the default manager as must be implemented by the components using it.

Pooling and object retrieval is based on the name of the provided object/prefab. It is basically the name of the object truncated to seven characters but allowing fewer. This needs to be taken in consideration when spawning similarly named prefabs using the same ObjectPoolManager to avoid naming collisions.


## Static Properties

- `ObjectPoolManager DefaultObjectPoolManager`: Default pool manager. If none is set, a new one is created and added to the scene. 

## Members

### Public Properties

- `Transform PoolContainer`: *(Readonly)* The container serving as parent for the pooled object. Defaults to the managers own transform if null.

### Editor Properties

- `bool _registerAsDefault`: Will register itself as default pool manager when enabled, overwriting the current one. Default: `true`

### Public Methods

- `GameObject Spawn(GameObject toSpawn, Vector3 spawnPosition, Quaternion spawnRotation)`: Spawns (create new or return unused) a new pooled instance at a position with a rotation. Will use the PoolContainer property of the manager as parent for the new instance.
- `GameObject Spawn(GameObject toSpawn, Vector3 spawnPosition, Quaternion spawnRotation, Transform attachParent)`: Spawns (create new or return unused) a new pooled instance at a position with a rotation.
- `void ReturnToPool(GameObject toReturn)`: Returns an object to it's pool.
- `ObjectPool GetObjectPoolInfo(GameObject go)`: Returns the pool associated with an object based on its name (see ObjectPool.GetPoolId()).
