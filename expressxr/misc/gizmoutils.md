# GizmoUtils

Class in [ExPresSXR.Misc](./expressxr.misc.md)

Inherits from `System.Object`

## Summary


An utility class to draw a few more Gizmo shapes.

If you want your gizmos to use local coordinates and scale and rotate with your object,
be sure to pass it's Transform as  <code>atTransform</code> .


```csharp
public static class GizmoUtils
```

## Fields

|Name|Description|
|:---|:---|
|[ARCH_RADIUS](./expressxr.misc.gizmoutils.arch_radius.md)|Radius of the arch when drawing a DrawMinMaxArc.|
|[DEFAULT_LABEL_SIZE](./expressxr.misc.gizmoutils.default_label_size.md)|Default size for labels (=Unity's default).|
|[END_LINE_LENGTH](./expressxr.misc.gizmoutils.end_line_length.md)|Length of the end marker when drawing a MinMaxLine or arc.|
|[ROTATION_SPAN_END_LENGTH](./expressxr.misc.gizmoutils.rotation_span_end_length.md)|Line length when drawing the end marker of a MinMaxRotationSpan.|
|[ROTATION_SPAN_RADIUS](./expressxr.misc.gizmoutils.rotation_span_radius.md)|Line length when drawing the arc of a MinMaxRotationSpan.|
|[ROTATION_SPAN_VALUE_LENGTH](./expressxr.misc.gizmoutils.rotation_span_value_length.md)|Line length when drawing the value marker of a MinMaxRotationSpan.|
|[VALUE_LINE_LENGTH](./expressxr.misc.gizmoutils.value_line_length.md)|Length of the value marker when marking (Value)MinMaxLine or arc.|

## Methods

|Name|Description|
|:---|:---|
|[DrawGrid(Vector3,Vector2,Vector2,Color,Color,Transform,string,string,string,string)](./expressxr.misc.gizmoutils.drawgrid.md)|Draws a grid with the given up-vector and the specified number of intersecting lines.|
|[DrawLabel(string,Vector3,Color,FontStyle,int,TextAnchor,Transform)](./expressxr.misc.gizmoutils.drawlabel-3.md)|Draws a text at a position if it is not empty with the given color, fontSize, fontStyle and text anchor.|
|[DrawLabel(string,Vector3,Color,Transform)](./expressxr.misc.gizmoutils.drawlabel-2.md)|Draws a text at a position if it is not empty. Defaults to white text with size 11 and text anchor at the top left.|
|[DrawLabel(string,Vector3,GUIStyle,Transform)](./expressxr.misc.gizmoutils.drawlabel-4.md)|Draws a text at a position with the provided GuiStyle. If the guiStyle is null, GuiStyle.none will be used. An empty (or whitespace) text will be ignored.|
|[DrawLabel(string,Vector3,Transform)](./expressxr.misc.gizmoutils.drawlabel-1.md)|Draws a text at a position if it is not empty. Defaults to white text with size 11 and text anchor at the top left.|
|[DrawMarkerLineAt(Vector3,float,Color,Vector3,Transform,string)](./expressxr.misc.gizmoutils.drawmarkerlineat.md)|Draws a marker line with the provided properties.|
|[DrawMinMaxArc(float,float,Color,Color,Color,Vector3,Vector3,Transform,string,string,string)](./expressxr.misc.gizmoutils.drawminmaxarc.md)|Draws an arc between two angles (minimum and maximum) relative to the normal plane defined by  <code>localNormal</code>   and origin  <code>localOffset</code> .|
|[DrawMinMaxLine(Vector3,Vector3,Color,Color,Color,Vector3,Transform,string,string)](./expressxr.misc.gizmoutils.drawminmaxline.md)|Draws a line between two points (minimum and maximum) with a marker at each end.|
|[DrawMinMaxRotationSpan(Quaternion,Quaternion,Color,Color,Color,Vector3,Vector3,Vector3,Transform,string,string)](./expressxr.misc.gizmoutils.drawminmaxrotationspan.md)|Draws an span between two rotations (minimum and maximum) with a marker at each end.|
|[DrawMinMaxValueArc(float,float,float,Color,Color,Color,Color,Vector3,Vector3,Transform,string,string,string)](./expressxr.misc.gizmoutils.drawminmaxvaluearc.md)|Draws an arc between two angles (minimum and maximum) relative to the normal plane defined by  <code>localNormal</code> . and origin  <code>localOffset</code> .|
|[DrawMinMaxValueLine(Vector3,Vector3,float,Color,Color,Color,Color,Vector3,Transform,string,string,string)](./expressxr.misc.gizmoutils.drawminmaxvalueline.md)|Draws a line between two points (minimum and maximum) with a marker at each end and a marker highlighting between these two values.|
|[DrawMinMaxValueRotationSpan(Quaternion,Quaternion,float,Color,Color,Color,Color,Vector3,Vector3,Vector3,Transform,string,string,string)](./expressxr.misc.gizmoutils.drawminmaxvaluerotationspan.md)|Draws a span between two rotations (minimum and maximum) with a marker at each end and another one for the current value.|
|[DrawWireCube(Vector3,Vector3,Transform,string,string)](./expressxr.misc.gizmoutils.drawwirecube.md)|Draws a wire cube with the given size.|

