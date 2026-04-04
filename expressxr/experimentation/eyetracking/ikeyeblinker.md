# IKEyeBlinker

Class in [ExPresSXR.Experimentation.EyeTracking](./expressxr.experimentation.eyetracking.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Animates the blend shapes of a SkinnedMeshRenderer to make the eyes blink. One can either use the openness values from eye-tracking or random intervals.

The SkinnedMeshRenderer must have the proper blendshapes set up for this to work.

To get the blendshapes' index, find it in the editor. Right-click and Copy the 'Property Path'. 
Paste it somewhere and use the number in the short string as index.


```csharp
public class IKEyeBlinker : MonoBehaviour
```

## Enums

|Name|Description|
|:---|:---|
|[BlinkBehaviorType](./expressxr.experimentation.eyetracking.ikeyeblinker.blinkbehaviortype.md)|Different types of eye blinking behaviors. `EyeTracking` requires a headset that supports and exposes the value via InputActions.|

## Fields

|Name|Description|
|:---|:---|
|[MAX_BLEND_VALUE](./expressxr.experimentation.eyetracking.ikeyeblinker.max_blend_value.md)|Defines the maximum value of a bend shape key.|

## Properties

|Name|Description|
|:---|:---|
|[BlinkBehavior](./expressxr.experimentation.eyetracking.ikeyeblinker.blinkbehavior.md)|Determines the provider used for triggering blinking.|

