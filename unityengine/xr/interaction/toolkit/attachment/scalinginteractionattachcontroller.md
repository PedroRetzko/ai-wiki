# ScalingInteractionAttachController

Class in [UnityEngine.XR.Interaction.Toolkit.Attachment](./unityengine.xr.interaction.toolkit.attachment.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


This is a copy-pasta from the `InteractionAttachController` since it it can not properly modified.
Rather having to overwrite 4 different functions to be able to adjust the logic of manipulating the y-axis, we chose to copy the whole class...
This is a dirty hack but we're hoping the feature can be deprecated with rework of the XRITK Affordance System, some time soon.


```csharp
public class ScalingInteractionAttachController : MonoBehaviour, IInteractionAttachController
```

## Enums

|Name|Description|
|:---|:---|
|[ManipulationXAxisMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationxaxismode-1.md)|Mode for what the x-axis (left/right) of the manipulation input does when controlling the anchor.|
|[ManipulationYAxisMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode-1.md)|Mode for what the y-axis (up/down) of the manipulation input does when controlling the anchor.|

## Methods

|Name|Description|
|:---|:---|
|[ResetOffset()](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.resetoffset.md)|Resets the offset of an attached interactable.|

## Properties

|Name|Description|
|:---|:---|
|[angleStabilization](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.anglestabilization.md)|Factor for stabilizing angle. This value represents the maximum angle (in degrees) over which angle stabilization will be applied. Larger values increase the range of stabilization, making the effect more pronounced over a greater angle.|
|[combineManipulationAxes](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.combinemanipulationaxes.md)|Whether to allow simultaneous vertical and horizontal rotation or simultaneous translation and horizontal rotation. Disable to allow only one axis of manipulation input at a time based on which axis is most actuated.|
|[enableDebugLines](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.enabledebuglines.md)|Enable debug lines for the attach transform offset and velocity vector.|
|[hasOffset](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.hasoffset.md)|Indicates whether the anchor currently has an offset applied.|
|[manipulationInput](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationinput.md)|Input to use for rotating or translating the attach point closer or further away. This effectively rotates or moves the selected grab interactable along the ray.|
|[manipulationRotateReferenceFrame](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationrotatereferenceframe.md)|The optional reference frame to define the rotation axes when the anchor is rotated when using manipulation input. When not set, vertical rotation (pitch) is around the local x-axis and horizontal rotation (yaw) is around the local y-axis of the anchor.|
|[manipulationRotateSpeed](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationrotatespeed.md)|Speed at which the anchor is rotated when using manipulation input.|
|[manipulationScaleSpeed](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationscalespeed.md)|Speed at which the anchor is translated when using manipulation input.|
|[manipulationTranslateSpeed](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationtranslatespeed.md)|Speed at which the anchor is translated when using manipulation input.|
|[manipulationXAxisMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationxaxismode-2.md)|Mode for what the x-axis (left/right) of the manipulation input does when controlling the anchor.|
|[manipulationYAxisMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.manipulationyaxismode-2.md)|Mode for what the y-axis (up/down) of the manipulation input does when controlling the anchor.|
|[maxAdditionalVelocityScalar](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.maxadditionalvelocityscalar.md)|Maximum additional velocity scaling factor for movement, interpolated by a quad bezier curve.|
|[minAdditionalVelocityScalar](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.minadditionalvelocityscalar.md)|Minimum additional velocity scaling factor for movement, interpolated by a quad bezier curve.|
|[momentumDecayScale](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.momentumdecayscale.md)|Decay scalar for momentum when triggered with push/pull gesture. Higher values will cause momentum to decay faster.|
|[momentumDecayScaleFromInput](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.momentumdecayscalefrominput.md)|Decay scalar for momentum when triggered with manipulation input. Higher values will cause momentum to decay faster.|
|[motionStabilizationMode](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.motionstabilizationmode.md)|Gets or sets the stabilization mode for the motion of the anchor. Determines how the anchor's position and rotation are stabilized relative to the followed transform.|
|[positionStabilization](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.positionstabilization.md)|Factor for stabilizing position. This value represents the maximum distance (in meters) over which position stabilization will be applied. Larger values increase the range of stabilization, making the effect more pronounced over a greater distance.|
|[pullVelocityBias](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.pullvelocitybias.md)|Adjusts the object's velocity calculation when moving towards the user. It modifies the distance-based calculation that determines the velocity scalar. <a href="unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.minadditionalvelocityscalar.md">minAdditionalVelocityScalar</a> <a href="unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.maxadditionalvelocityscalar.md">maxAdditionalVelocityScalar</a>|
|[pushVelocityBias](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.pushvelocitybias.md)|Adjusts the object's velocity calculation when moving away from the user. It modifies the distance-based calculation that determines the velocity scalar. <a href="unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.minadditionalvelocityscalar.md">minAdditionalVelocityScalar</a> <a href="unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.maxadditionalvelocityscalar.md">maxAdditionalVelocityScalar</a>|
|[smoothingSpeed](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.smoothingspeed.md)|Smoothing amount for the anchor's position and rotation. Higher values mean more smoothing occurs faster.|
|[smoothOffset](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.smoothoffset.md)|If true offset will be smoothed over time in XR Origin space. May present some instability if smoothing is toggled during an interaction.|
|[transformToFollow](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.transformtofollow.md)|Gets or sets the transform that the anchor should follow.|
|[useDistanceBasedVelocityScaling](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.usedistancebasedvelocityscaling.md)|Whether to use distance-based velocity scaling for anchor movement.|
|[useManipulationInput](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.usemanipulationinput.md)|Whether to use input-based manipulation for anchor movement.|
|[useMomentum](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.usemomentum.md)|Whether momentum is used when  <a href="unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.usedistancebasedvelocityscaling.md">useDistanceBasedVelocityScaling</a>  is active.|
|[zVelocityRampThreshold](./unityengine.xr.interaction.toolkit.attachment.scalinginteractionattachcontroller.zvelocityrampthreshold.md)|Scales anchor velocity from 0 to 1 based on z-velocity's deviation below a threshold. 0 means no scaling.|

