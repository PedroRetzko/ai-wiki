# ObjectPool

Class in [ExPresSXR.Minigames.Archery.ObjectPool](./expressxr.minigames.archery.objectpool.md)

Inherits from `System.Object`

## Summary


Helper class representing the data of a pool


```csharp
public class ObjectPool
```

## Constructors

|Name|Description|
|:---|:---|
|[ObjectPool(GameObject)](./expressxr.minigames.archery.objectpool.objectpool..ctor.md)|Creates a pool with the pool id for the provided game object. No object is created.|

## Fields

|Name|Description|
|:---|:---|
|[LookupString](./expressxr.minigames.archery.objectpool.objectpool.lookupstring.md)|Lookup string=(pool id) for this pool.|

## Methods

|Name|Description|
|:---|:---|
|[GetPoolId(GameObject)](./expressxr.minigames.archery.objectpool.objectpool.getpoolid.md)|Returns the pool id of an object (i.e. it's name capped at at most 7 characters).|
|[RetrieveUnusedInstance()](./expressxr.minigames.archery.objectpool.objectpool.retrieveunusedinstance.md)|Retrieves an unused instance (if possible) and reactivating it.|
|[ReturnInstance(GameObject,Transform)](./expressxr.minigames.archery.objectpool.objectpool.returninstance.md)|Returns an instance to the pool, deactivating it and updating it's parent if provided.|

