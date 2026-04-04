# GizmoUtils.DrawMinMaxLine(Vector3,Vector3,Color,Color,Color,Vector3,Transform,string,string)

Method in [GizmoUtils](./expressxr.misc.gizmoutils.md)

## Summary


Draws a line between two points (minimum and maximum) with a marker at each end.


```csharp
public static void DrawMinMaxLine(Vector3 minPos, Vector3 maxPos, Color minColor, Color maxColor, Color lineColor, Vector3 upVector, Transform atTransform = null, string minLabel = "", string maxLabel = "")
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Vector3` minPos|Minimal position.|
|`UnityEngine.Vector3` maxPos|Maximal position.|
|`UnityEngine.Color` minColor|Color of the minimum marker.|
|`UnityEngine.Color` maxColor|Color of the maximum marker.|
|`UnityEngine.Color` lineColor|Color of the line between the points.|
|`UnityEngine.Vector3` upVector|Determines the direction of the end markers.|
|`UnityEngine.Transform` atTransform|Transform context to draw the gizmo.|
|`string` minLabel|Text label to draw at the start (=min) of the marker line.|
|`string` maxLabel|Text label to draw at the end (=max) of the marker line.|

