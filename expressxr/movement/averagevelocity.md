# AverageVelocity

Class in [ExPresSXR.Movement](./expressxr.movement.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows calculating the average velocity of an object over time.


```csharp
public class AverageVelocity : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[GetAverageVelocity()](./expressxr.movement.averagevelocity.getaveragevelocity.md)|Retrieves the current estimated velocity.   Returns (0, 0, 0) if none and the GameObjects position if only one sample was gathered.|
|[HasEnoughSamples()](./expressxr.movement.averagevelocity.hasenoughsamples.md)|Can be used to check if enough samples(=`_numSamples`) have been gathered to calculate the average velocity.|

