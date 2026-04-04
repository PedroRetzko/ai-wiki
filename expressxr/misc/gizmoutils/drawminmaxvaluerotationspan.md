# GizmoUtils.DrawMinMaxValueRotationSpan(Quaternion,Quaternion,float,Color,Color,Color,Color,Vector3,Vector3,Vector3,Transform,string,string,string)

Method in [GizmoUtils](./expressxr.misc.gizmoutils.md)

## Summary


Draws a span between two rotations (minimum and maximum) with a marker at each end and another one for the current value.


```csharp
public static void DrawMinMaxValueRotationSpan(Quaternion minRotation, Quaternion maxRotation, float value, Color minColor, Color maxColor, Color spanColor, Color valueColor, Vector3 localOffset, Vector3 localNormal, Vector3 localForward, Transform atTransform = null, string minLabel = "", string maxLabel = "", string valueFormat = "")
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Quaternion` minRotation|Minimum rotation.|
|`UnityEngine.Quaternion` maxRotation|Minimum rotation.|
|`float` value|Value in the range of 0.0f to 1.0f.|
|`UnityEngine.Color` minColor|Color of the minimum marker.|
|`UnityEngine.Color` maxColor|Color of the maximum marker.|
|`UnityEngine.Color` spanColor|Color of the span between min and max.|
|`UnityEngine.Color` valueColor|Color of the value marker.|
|`UnityEngine.Vector3` localOffset|Pivot offset of the angle.|
|`UnityEngine.Vector3` localNormal|Normal of the plane where the markers are placed.|
|`UnityEngine.Vector3` localForward|Direction in the which the angle arc is oriented.|
|`UnityEngine.Transform` atTransform|Transform context to draw the gizmo.|
|`string` minLabel|Text label to draw at the min position.|
|`string` maxLabel|Text label to draw at the max position.|
|`string` valueFormat|Format used to display the value. No text will be shown if empty.|

