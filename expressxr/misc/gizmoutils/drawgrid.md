# GizmoUtils.DrawGrid(Vector3,Vector2,Vector2,Color,Color,Transform,string,string,string,string)

Method in [GizmoUtils](./expressxr.misc.gizmoutils.md)

## Summary


Draws a grid with the given up-vector and the specified number of intersecting lines.


```csharp
public static void DrawGrid(Vector3 center, Vector2 extents, Vector2 numTiles, Color outlineColor, Color gridColor, Transform atTransform = null, string blLabel = "", string brLabel = "", string tlLabel = "", string trLabel = "")
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Vector3` center|Position of the gird.|
|`UnityEngine.Vector2` extents|Extents of the gird.|
| size|Size of the grid.|
|`UnityEngine.Vector2` numTiles|Number of tiles in the grid.|
|`UnityEngine.Color` outlineColor|Color of the outline.|
|`UnityEngine.Color` gridColor|Color of the grid lines.|
|`UnityEngine.Transform` atTransform|Transform context to draw the gizmo.|
|`string` blLabel|Text label to draw at the bottom left grid.|
|`string` brLabel|Text label to draw at the bottom right grid.|
|`string` tlLabel|Text label to draw at the top left grid.|
|`string` trLabel|Text label to draw at the top right grid.|

