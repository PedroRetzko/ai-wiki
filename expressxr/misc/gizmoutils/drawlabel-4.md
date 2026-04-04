# GizmoUtils.DrawLabel(string,Vector3,GUIStyle,Transform)

Method in [GizmoUtils](./expressxr.misc.gizmoutils.md)

## Summary


Draws a text at a position with the provided GuiStyle.
If the guiStyle is null, GuiStyle.none will be used.
An empty (or whitespace) text will be ignored.


```csharp
public static void DrawLabel(string text, Vector3 position, GUIStyle guiStyle, Transform atTransform = null)
```

## Parameters

|Name|Description|
|:---|:---|
|`string` text|Text to be displayed.|
|`UnityEngine.Vector3` position|Position to draw at.|
|`UnityEngine.GUIStyle` guiStyle|GuiStyle for the text.|
|`UnityEngine.Transform` atTransform|Transform context to draw the gizmo.|

