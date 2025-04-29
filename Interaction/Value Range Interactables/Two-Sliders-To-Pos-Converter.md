# Two Sliders To Pos Combiner

*abstract generic class in ExPresSXR.Interaction.ValueRangeInteractable.ValueCombiner*  


## Description

This class is used to combine the values of two (float) slider as there seems to be no easy way of adding multiple sliders as of determining which handle is currently selected. The result is that both sliders always move.  
Instead we use two float sliders and this script to combine them.


## Members

### Editor Properties

- `Slider _xSlider`: Slider used to manipulate the x-axis.
- `Slider _ySlider`: Slider used to manipulate the y-axis.
- `float _height`: The y-offset of the position returned. Default: `0.0f`.
- `Vector2 _minPosition`: The minimum offset of the slider at value '0'. Default: `(-0.42f, -0.42f)`.
- `Vector2 _maxPosition`: The maximum offset of the slider at value '1'. Default: `(0.42f, 0.42f)`.

### Public Properties

- `Vector3 Value`: Value that is manipulated by a slider each for the x- and z-axis. The value is a Vector3 to be used directly as position.


### Events

- `UnityEvent<Vector3> OnNewPosition`: Event emitted when the value changes.