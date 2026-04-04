# ExcavationGame

Class in [ExPresSXR.Minigames.Excavation](./expressxr.minigames.excavation.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


The main game logic of a brush-based excavation game.


```csharp
public class ExcavationGame : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnAllCompleted](./expressxr.minigames.excavation.excavationgame.onallcompleted.md)|Emitted once all zones are completed.|

## Methods

|Name|Description|
|:---|:---|
|[EnforceZonesGranularity()](./expressxr.minigames.excavation.excavationgame.enforcezonesgranularity.md)|Sets the _granularity of every zone. Used internally for the editor.|
|[StartCompletionCheck()](./expressxr.minigames.excavation.excavationgame.startcompletioncheck.md)|Checks if the average of the draw channel is above the completion threshold and emits the completion event if so.|

## Properties

|Name|Description|
|:---|:---|
|[GridHeight](./expressxr.minigames.excavation.excavationgame.gridheight.md)|Number of vertical segment of the grid. Always a power of two and equal to the GridWidth.|
|[GridSize](./expressxr.minigames.excavation.excavationgame.gridsize.md)|Number of segments of each axis of the grid. Both values are equal and always a power of two.|
|[GridWidth](./expressxr.minigames.excavation.excavationgame.gridwidth.md)|Number of horizontal segment of the grid. Always a power of two and equal to the GridHeight.|

