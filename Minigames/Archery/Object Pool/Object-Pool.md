# Object Pool

*helper class in ExPresSXR.Minigames.Archery.ObjectPool*  

## Description

Class for storing data for a pool managed by an [Object Pool Manager](Object-Pool-Manager).

## Members

### Public Properties

- `string LookupString`: *(Readonly)* Lookup string=(pool id) for this pool.
- `Queue<GameObject> _inactiveObjects`: *(Readonly)* Queue of inactive, but already existing objects of the pool.

### Public Methods

- `ObjectPool(GameObject go)`: Creates a pool with the pool id for the provided game object. No object is created.
- `GameObject RetrieveUnusedInstance()`: Retrieves an unused instance (if possible) and reactivating it.
- `void ReturnInstance(GameObject go, Transform setParent = null)`: Returns an instance to the pool, deactivating it and updating it's parent if provided.

### Static Methods

- `string GetPoolId(GameObject go)`: Returns the pool id of an object (i.e. it's name capped at at most 7 characters).