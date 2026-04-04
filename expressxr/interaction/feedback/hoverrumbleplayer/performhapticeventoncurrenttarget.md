# HoverRumblePlayer.PerformHapticEventOnCurrentTarget(RumbleDescription,HapticImpulsePlayer)

Method in [HoverRumblePlayer](./expressxr.interaction.feedback.hoverrumbleplayer.md)

## Summary


Use this function to send haptic Events to the current hapticTarget.
Note: If targetOverride is active the hapticTarget will be updated automatically.


```csharp
public void PerformHapticEventOnCurrentTarget(RumbleDescription rumble, HapticImpulsePlayer targetOverride = null)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Interaction.Feedback.RumbleDescription](./expressxr.interaction.feedback.rumbledescription.md) rumble|Rumble to be performed.|
|`UnityEngine.XR.Interaction.Toolkit.Inputs.Haptics.HapticImpulsePlayer` targetOverride|Optional target override.|

