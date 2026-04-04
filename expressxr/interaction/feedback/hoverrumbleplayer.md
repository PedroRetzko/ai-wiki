# HoverRumblePlayer

Class in [ExPresSXR.Interaction.Feedback](./expressxr.interaction.feedback.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows playing a rumble based on hover events of an interactable.


```csharp
public class HoverRumblePlayer : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[PerformDefaultHapticEventOnCurrentTarget()](./expressxr.interaction.feedback.hoverrumbleplayer.performdefaulthapticeventoncurrenttarget.md)|Performs the rumble specified by '_defaultRumble'.|
|[PerformHapticEventOnCurrentTarget(RumbleDescription,HapticImpulsePlayer)](./expressxr.interaction.feedback.hoverrumbleplayer.performhapticeventoncurrenttarget.md)|Use this function to send haptic Events to the current hapticTarget. Note: If targetOverride is active the hapticTarget will be updated automatically.|

## Properties

|Name|Description|
|:---|:---|
|[FindTargetOnHover](./expressxr.interaction.feedback.hoverrumbleplayer.findtargetonhover.md)|If enabled and attached to a XRBaseInteractable automatically updates the hapticTarget with the latest hovering controller.|
|[HapticsTarget](./expressxr.interaction.feedback.hoverrumbleplayer.hapticstarget.md)|HapticImpulsePlayer to receive haptic events.|

