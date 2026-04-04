# HeadGazeController

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Wraps an `XRRayInteractor` to be able to interact within the VR without controllers only by focusing the head's direction on an interactable object.  

It is recommended to only use UI and teleportation interactions with this controller as there is no way of physically interacting with or holding onto objects.

Interactions are performed by focusing the head on an interactable object for the duration of `timeToSelect`. During this time the `HeadGazeReticle` will be shown to give a visual indication of the existence and progress of an interaction.
To cancel or reset an active interaction the head can be moved which will also hide the reticle.

Unity's input system requires an input device to create a `InputAction` that can be interpreted as a select action for the `Action Base XR Origin`.
This is done via a "fake" InputDevice the "HeadGazeInputDevice" and the "HeadGazeSelect"-InputAction. For testing purposes, the InputAction also supports triggering it via the Mouse Forward/Button 4 and the enter key on your keyboard. For this to work you'll need to have your game focussed and a mouse/keyboard must be connected. So this option might not be available with your setup.


```csharp
public class HeadGazeController : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[PerformInteractionReference](./expressxr.rig.headgazecontroller.performinteractionreference.md)|Should be an input interaction that is used for performing any interaction|
|[PreventInteractionReference](./expressxr.rig.headgazecontroller.preventinteractionreference.md)|Should be an input action that is used for canceling any interaction|

## Properties

|Name|Description|
|:---|:---|
|[CanReselect](./expressxr.rig.headgazecontroller.canreselect.md)|Whether or not multiple interactions can be performed when keeping the focus on an interactable.|
|[HeadGazeReticle](./expressxr.rig.headgazecontroller.headgazereticle.md)|The reticle used to indicate head gaze interactions.|
|[TeleportationEnabled](./expressxr.rig.headgazecontroller.teleportationenabled.md)|Whether or not the head gaze can be used to teleport.|
|[TimeToSelect](./expressxr.rig.headgazecontroller.timetoselect.md)|The time in seconds needed to focus the head gaze to interact.|

