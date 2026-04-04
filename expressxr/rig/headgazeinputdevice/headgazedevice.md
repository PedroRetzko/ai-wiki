# HeadGazeDevice

Class in [ExPresSXR.Rig.HeadGazeInputDevice](./expressxr.rig.headgazeinputdevice.md)

Inherits from `UnityEngine.InputSystem.InputDevice`

## Summary


Defines a (virtual) InputDevice for triggering select InputActions used for the use HeadGaze.
This is done so the device does not interfere with other devices and their specific logic as well as making the input easier to recognize.


```csharp
public class HeadGazeDevice : InputDevice
```

## Methods

|Name|Description|
|:---|:---|
|[MakeCurrent()](./expressxr.rig.headgazeinputdevice.headgazedevice.makecurrent.md)|Sets the device as current device of that type.|
|[SetHeadGazeSelectPressed()](./expressxr.rig.headgazeinputdevice.headgazedevice.setheadgazeselectpressed.md)|Sets the state of the headGazeSelect to pressed/down (1.0f).|
|[SetHeadGazeSelectReleased()](./expressxr.rig.headgazeinputdevice.headgazedevice.setheadgazeselectreleased.md)|Sets the state of the headGazeSelect to released/up (0.0f).|

## Properties

|Name|Description|
|:---|:---|
|[All](./expressxr.rig.headgazeinputdevice.headgazedevice.all.md)|Returns a readonly list of all head gaze devices (always empty).|
|[Current](./expressxr.rig.headgazeinputdevice.headgazedevice.current.md)|Current HeadGazeDevices and a list of HeadGazeDevices|
|[HeadGazeSelect](./expressxr.rig.headgazeinputdevice.headgazedevice.headgazeselect.md)|The input action used for selecting via head gaze.|

