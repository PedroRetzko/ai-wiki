# Head Gaze State

*class in ExPresSXR.Rig.HeadGazeInputDevice / Extends InputDevice*  
*Internal Str added via Component Menu*

## Description

Stores the state an HeadGazeDevice, i.e. the status of all the buttons/values of the device.

## Members

### Public Properties

- `FourCC format`:  *readonly* Unique identifier for this device that is added to each state. Default: `HEAD`
- `ushort headGazeSelect`: Stores the pressed status of the `headGazeSelect` button input.  
InputControl: `name = "headGazeSelect", layout = "Button", bit = 0`