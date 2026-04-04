# ExcavationBrush

Class in [ExPresSXR.Minigames.Excavation](./expressxr.minigames.excavation.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A component that allows drawing on an excavation area.

This is done by casting a raycast in the local *up* direction of this component.
If it hits an excavation area, it will automatically draw on it with a strength relative to the distance.


```csharp
public class ExcavationBrush : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnBrushingStarted](./expressxr.minigames.excavation.excavationbrush.onbrushingstarted.md)|Emitted once brushing starts.|
|[OnBrushingStopped](./expressxr.minigames.excavation.excavationbrush.onbrushingstopped.md)|Emitted once brushing ends.|

