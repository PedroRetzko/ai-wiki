# Map Point Manager

*class in ExPresSXR.Movement / Extends MonoBehavior*  
*Component added via Component Menu / GameObject instantiable via ExPresS XR/Movement/Map Point Teleport/Manager*

## Description

Manages a set of MapPoints controlling the behavior of MapPoints during TP-Mode.  

For controlling what is shown when the player is present and what not, use a PlayerDetector on the MapPoints themselves.  

## Members

### Editor Properties

- `List<MapPoint> _mapPoints`: Map points to be managed.
- `MapPoint _initialMapPoint`: Map Point which is initially active.
- `InputActionReference _leftTeleportModeActivate`: InputActionReference to the action that enters TP-Mode with the left hand.
- `InputActionReference _rightTeleportModeActivate`: InputActionReference to the action that enters TP-Mode with the right hand.
- `InputActionReference _leftTeleportModeCancel`: InputActionReference to the action that cancels TP-Mode with the left hand.
- `InputActionReference _rightTeleportModeCancel`: InputActionReference to the action that cancels TP-Mode with the right hand.

### Public Methods

- `void SwitchMapPoint(MapPoint newMapPoint)`: Deactivates the current active MapPoint and switches to the new one.
- `void SetMapPointsActive(bool mapPointActive)`: Sets all MapPoints active or inactive.
- `void CreateNewMapPointObject()`: Creates the a new MapPoint.  
*Attention!:* Only available in the editor.

## Constants

- `string MAP_POINT_LOCATION = "Movement/Map Point"`: ExPresS XR Prefab Path to the default 'Map Point'-Prefab.
- `float POST_TELEPORT_WAIT_TIME = 0.1f`: Time in seconds after a canceled teleport after which the objects visible in TP Mode will be hidden. 