# ScalingRayInteractor

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `UnityEngine.XR.Interaction.Toolkit.Interactors.XRRayInteractor`

## Summary


Allows ray interactions with XRInteractables whilst also allowing them to be scaled, if they were configured as a `ExPresSXRInteractable`.

Uses the RayInteractors `anchorControl`-Mode to de-/activate scaling or translation.
The differentiation for anchorControl and scaling is handled via the anchorControlMode.


```csharp
public class ScalingRayInteractor : XRRayInteractor
```

## Properties

|Name|Description|
|:---|:---|
|[AnchorControlMode](./expressxr.rig.scalingrayinteractor.anchorcontrolmode.md)|Determines how the anchorControl/scaling InputActions (Joystick up/down) are handled.|
|[ScaleSpeed](./expressxr.rig.scalingrayinteractor.scalespeed.md)|How fast the scale is in-/decreased. Will be synchronized with deltaTime.|

