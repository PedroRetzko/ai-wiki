# Excavation Brush

*class in ExPresSXR.Minigames.Excavation / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

A component that allows drawing on an excavation area.  
This is done by casting a raycast in the local *up* direction of this component.
If it hits an excavation area, it will automatically draw on it with a strength relative to the distance.

## Members


### Editor Properties

- `float _brushSize`: The size of the brush. Default: `10.0f`
- `ColorChannel.Channels _drawChannel`: The color channel to be used to draw with this brush. Default: `ColorChannel.Channels.R`
- `float _minDrawDistance`: Minimum distance to the target area to be able to draw. Default: `0.0f`
- `float _maxDrawDistance`: Maximum distance to the target area to be able to draw. Default: `0.09f`
- `float _brushSphereCastRadius`: Radius of the sphere cast to detect the area. Default: `0.04f`
- `float _maxDrawStrength`: Maximum opacity at minimal distance. Default: `0.3f`; Range: `[0.0f, 1.0f]`

## Events

- `UnityEvent OnBrushingStarted`: UnityEvent OnBrushingStarted
- `UnityEvent OnBrushingStopped`: Emitted once brushing ends.