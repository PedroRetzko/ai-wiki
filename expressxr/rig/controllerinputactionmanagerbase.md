# ControllerInputActionManagerBase

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Use this class to mediate the interactors for a controller under different interaction states
and the input actions used by them.


```csharp
public class ControllerInputActionManagerBase : MonoBehaviour
```

## Remarks


If the teleport ray input is engaged, the Ray Interactor used for distant manipulation is disabled
and the Ray Interactor used for teleportation is enabled. If the Ray Interactor is selecting and it
is configured to allow for attach transform manipulation, all locomotion input actions are disabled
(teleport ray, move, and turn controls) to prevent input collision with the manipulation inputs used
by the ray interactor.
<br /> 
A typical hierarchy also includes an XR Interaction Group component to mediate between interactors.
The interaction group ensures that the Direct and Ray Interactors cannot interact at the same time,
with the Direct Interactor taking priority over the Ray Interactor.


## Fields

|Name|Description|
|:---|:---|
|[_rayInteractorChanged](./expressxr.rig.controllerinputactionmanagerbase._rayinteractorchanged.md)|Event fired when the active ray interactor changes between interaction and teleport.|

## Properties

|Name|Description|
|:---|:---|
|[NearFarEnableTeleportDuringNearInteraction](./expressxr.rig.controllerinputactionmanagerbase.nearfarenableteleportduringnearinteraction.md)|With the Near-Far Interactor, if true, teleport will be enabled during near interaction. If false, teleport will be disabled during near interaction.|
|[SmoothMotionEnabled](./expressxr.rig.controllerinputactionmanagerbase.smoothmotionenabled.md)|If true, continuous movement will be enabled. If false, teleport will be enabled.|
|[SmoothTurnEnabled](./expressxr.rig.controllerinputactionmanagerbase.smoothturnenabled.md)|If true, continuous turn will be enabled. If false, snap turn will be enabled. Note: If smooth motion is enabled and enable strafe is enabled on the continuous move provider, turn will be overridden in favor of strafe.|
|[UiScrollingEnabled](./expressxr.rig.controllerinputactionmanagerbase.uiscrollingenabled.md)|If true, UI scrolling will be enabled. Locomotion will be disabled when pointing at UI to allow it to be scrolled.|

