# RumbleUtility

Class in [ExPresSXR.Interaction.Feedback](./expressxr.interaction.feedback.md)

Inherits from `System.Object`

## Summary


A set of utility functions to perform rumbles on HapticImpulsePlayers, supporting the use of HapticImpulsePlayerProxies.


```csharp
public static class RumbleUtility
```

## Methods

|Name|Description|
|:---|:---|
|[FindHapticsOfTransform(Transform)](./expressxr.interaction.feedback.rumbleutility.findhapticsoftransform.md)|Finds a HapticImpulsePlayer of the provided Transform respecting HapticImpulsePlayerProxies. To support the use with interactables, the parent of fromTransform will also be searched as fallback.|
|[PerformConstantRumble(float,float,HapticImpulsePlayer)](./expressxr.interaction.feedback.rumbleutility.performconstantrumble.md)|Triggers a constant rumble with the given strength for the given duration on the target (if possible).|
|[PerformRumble(RumbleDescription,HapticImpulsePlayer)](./expressxr.interaction.feedback.rumbleutility.performrumble.md)|Triggers an Rumble Event for a duration with the given strength on the target (if possible).|

