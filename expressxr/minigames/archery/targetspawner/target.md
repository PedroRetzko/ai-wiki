# Target

Class in [ExPresSXR.Minigames.Archery.TargetSpawner](./expressxr.minigames.archery.targetspawner.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A base class for an archery target supporting pooling, being hit and scoring.


```csharp
public class Target : MonoBehaviour, IPoolObject
```

## Fields

|Name|Description|
|:---|:---|
|[OnHit](./expressxr.minigames.archery.targetspawner.target.onhit.md)|Emitted on hit with the points of this target and if it was good or bad.|

## Methods

|Name|Description|
|:---|:---|
|[ApplyForce(Vector3)](./expressxr.minigames.archery.targetspawner.target.applyforce.md)|Impulse force to be applied to the target.|
|[HandlePoolRetrieved()](./expressxr.minigames.archery.targetspawner.target.handlepoolretrieved.md)|Gets automatically executed when the object is retrieved from a pool.|
|[HandlePoolReturned()](./expressxr.minigames.archery.targetspawner.target.handlepoolreturned.md)|Gets automatically executed when the object is returned to a pool.|
|[Hit()](./expressxr.minigames.archery.targetspawner.target.hit.md)|Called when the target is hit.|

## Properties

|Name|Description|
|:---|:---|
|[ArrowAttach](./expressxr.minigames.archery.targetspawner.target.arrowattach.md)|Transform  used to attach arrows to. All children will be removed when this target is returned to a pool. Defaults to itt's own transform if none is provided.|
|[ScoreManagers](./expressxr.minigames.archery.targetspawner.target.scoremanagers.md)|Score Managers that will be notified upon hitting this target.|

