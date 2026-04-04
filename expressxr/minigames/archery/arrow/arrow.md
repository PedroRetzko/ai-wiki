# Arrow

Class in [ExPresSXR.Minigames.Archery.Arrow](./expressxr.minigames.archery.arrow.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Implements an arrow that can be shot, pooled and sticks on impact.
For a nice arch when shooting an arrow it is recommended to add two rigid bodies to the GameObject. One at the feathered end and one at the tip.
To detect hits, a [HitDetector](Hit-Detector) is needed.


```csharp
public class Arrow : MonoBehaviour, IShootable, IPoolObject
```

## Fields

|Name|Description|
|:---|:---|
|[OnNonTargetHit](./expressxr.minigames.archery.arrow.arrow.onnontargethit.md)|Emitted when the arrow hits not a target.|
|[OnTargetHit](./expressxr.minigames.archery.arrow.arrow.ontargethit.md)|Emitted when the arrow hits a target.|

## Methods

|Name|Description|
|:---|:---|
|[HandlePoolRetrieved()](./expressxr.minigames.archery.arrow.arrow.handlepoolretrieved.md)|Gets automatically executed when the object is retrieved from a pool.|
|[HandlePoolReturned()](./expressxr.minigames.archery.arrow.arrow.handlepoolreturned.md)|Gets automatically executed when the object is returned to a pool.|
|[Shoot(Vector3)](./expressxr.minigames.archery.arrow.arrow.shoot.md)|Handles being shot in a direction.|

