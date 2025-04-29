# Gizmo Utils

*static class in ExPresSXR.Misc*  

## Description

A class with utility functions for drawing gizmos.

## Members

### Static Methods

- `void DrawMarkerLineAt(Vector3 pos, float length, Color color, Vector3 upVector, Transform atTransform = null)`: Draws a marker line with the provided properties.
- `void DrawMinMaxLine(Vector3 minPos, Vector3 maxPos, Color minColor, Color maxColor, Color lineColor, Vector3 upVector, Transform atTransform = null)`: Draws a line between two points (minimum and maximum) with a marker at each end.
- `DrawMinMaxValueLine(Vector3 minPos, Vector3 maxPos, float value, Color minColor, Color maxColor, Color lineColor, Color valueColor, Vector3 upVector, Transform atTransform = null)`: Draws a line between two points (minimum and maximum) with a marker at each end and a marker highlighting between these two values.
- `void DrawGrid(Vector3 center, Vector2 extents, Vector2 numTiles, Color outlineColor, Color gridColor, Transform atTransform = null)`: Draws a grid with the given up-vector and the specified number of intersecting lines.
- `void DrawMinMaxArc(float minAngle, float maxAngle, Color minColor, Color maxColor, Color arcColor, Vector3 localOffset, Vector3 localNormal, Transform atTransform = null)`: Draws an arc between two angles (minimum and maximum) relative to the normal plane defined by `localNormal` and origin `localOffset`.
- `DrawMinMaxValueArc(float minAngle, float maxAngle, float value, Color minColor, Color maxColor, Color arcColor, Color valueColor, Vector3 localOffset, Vector3 localNormal, Transform atTransform = null)`: Draws an arc between two angles (minimum and maximum) relative to the normal plane defined by `localNormal` and origin `localOffset`.
- `DrawMinMaxRotationSpan(Quaternion minRotation, Quaternion maxRotation, Color minColor, Color maxColor, Color spanColor, Vector3 localOffset, Vector3 localNormal, Vector3 localForward, Transform atTransform = null)`: Draws an span between two rotations (minimum and maximum) with a marker at each end.
- `DrawMinMaxValueRotationSpan(Quaternion minRotation, Quaternion maxRotation, float value, Color minColor, Color maxColor, Color spanColor, Color valueColor, Vector3 localOffset, Vector3 localNormal, Vector3 localForward, Transform atTransform = null)`: Draws an span between two rotations (minimum and maximum) with a marker at each end and another one for the current value.
- `void DrawLabel(string text, Vector3 position, Transform atTransform = null)`: Draws a text at a position. Defaults to white text with size 11 and text anchor at the top left.
- `void DrawLabel(string text, Vector3 position, Color color, FontStyle fontStyle = FontStyle.Normal, int fontSize = DEFAULT_LABEL_SIZE, TextAnchor alignment = TextAnchor.UpperLeft, Transform atTransform = null)`: Draws a text at a position with the given color, fontSize, fontStyle and text anchor.
- `void DrawLabel(string text, Vector3 position, GUIStyle guiStyle, Transform atTransform = null)`: Draws a text at a position with the provided GuiStyle. If the guiStyle is null, GuiStyle.none will be used.

### Constants

- `float END_LINE_LENGTH = 0.015f`: Length of the end marker when drawing a MinMaxLine or arc.
- `float VALUE_LINE_LENGTH = 0.01f`: Length of the value marker when marking (Value)MinMaxLine or arc.
- `float ARCH_RADIUS = 0.15f`: Radius of the arch when drawing a DrawMinMaxArc.
- `float ROTATION_SPAN_END_LENGTH = 0.25f`: Line length when drawing the end marker of a MinMaxRotationSpan.
- `float ROTATION_SPAN_VALUE_LENGTH = 0.2f`: Line length when drawing the value marker of a MinMaxRotationSpan.
- `float ROTATION_SPAN_RADIUS = 0.1f`: Line length when drawing the arc of a MinMaxRotationSpan.
- `float DEFAULT_LABEL_SIZE = 11f`: Default size for labels (=Unity's default).