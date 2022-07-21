# Play Area Bounding Box

*class in ExPresSXR.Rig / Extends MonoBehavior*

## Description

Displays the play area of the VR headset configured via the underlying VR software, e.g. Steam VR or Oculus.

If the play area is configured to use an area and this Component is enabled a box will be drawn, only showing when the player gets to close. One can decide to use Unity's default material or a custom one by changing `useCustomBoundingBoxMaterial`.

If the play area is configured for standing position the native play area bounds will not be shown. If a visual hint is wanted anyways, set `useCustomBoundingBoxMaterial = true`. This will draw a bounding box with 1m x 1m at the standing position.

## Members

### Public Methods

- `void UpdateBoundaryVisibility()`: Updates the visibility of the custom bounding box.

### Public Properties

- `bool useCustomBoundingBoxMaterial`: If enabled replaces Unity's bounding box highlighter with the bounding box.

## Constants

- `float DEFAULT_ROOM_HEIGHT`: Default height in meters of the bounding box, as most of the bounding boxes don#t provide a height. (Value = 2.5f).
