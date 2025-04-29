# Excavation Game

*class in ExPresSXR.Minigames.Excavation / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

This components defines an excavation game. It needs an ExcavationArea, multiple ExcavationZones and an excavation brush.  
Based on a granularity you can define zones that need to be excavated. Upon completing all zones the excavation game is finished.  

To check for completion it is recommended to use a Timer stating the completion check, which will then emit an event if completed. *Do not call the completion check too often as the operation is really expensive, about once per second is enough*.  
To check for completion of individual zones, i.e. for allow grabbing uncovered artifacts, you can use the events of the excavation zones themselves.  

The game supports multiple colors but the example shader taking care of indenting the surface is based only on a single color. If you need multiple colors, the logic in the shader can be expanded/adjusted to your needs.

## Members

### Public Properties

- `int GridWidth`: *(Readonly)* Number of horizontal segment of the grid. Always a power of two and equal to the GridHeight.
- `int GridHeight`: *(Readonly)* Number of vertical segment of the grid. Always a power of two and equal to the GridWidth.
- `int GridSize`: *(Readonly)* Number of segments of each axis of the grid. Both values are equal and always a power of two.

### Editor Properties

- `int _granularity`: Granularity of the area, i.e. how often it is subdivided. Both width and height will have 2^{_granularity} segments.
- `ExcavationZone[] _zones`: Excavation zones defining which areas need to be excavated and to which extent.
- `ExcavationArea _area`: Area be checked when evaluating the excavation progress.
- `Transform _gridTransform`: Transform where the grid will be drawn.
- `Vector2 _gridGizmoDrawScale`: Width and height of the grid gizmos so it can be custom fit with the excavation area. Only used for debugging to line up the excavation zones. Default: `(1, 1)`

### Public Methods

- `void StartCompletionCheck()`: Checks if the average of the draw channel is above the completion threshold and emits the completion event if so.
- `void EnforceZonesGranularity()`: Sets the _granularity of every zone. Used internally for the editor.

## Events

- `UnityEvent OnAllCompleted`: Emitted once all zones are completed.

## Constants

- `float BIG_CORNER_MARKER_SIZE = 0.02f`: Utility value for the big corner gizmo sphere.
- `float SMALL_CORNER_MARKER_SIZE = 0.01f`: Utility value for the small corner gizmo sphere.