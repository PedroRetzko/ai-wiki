# IKEyeDirections

Class in [ExPresSXR.Experimentation.EyeTracking](./expressxr.experimentation.eyetracking.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Animates the blend shapes of a SkinnedMeshRenderer to make the look in a direction using eye-tracking values.

The SkinnedMeshRenderer must have the proper blendshapes set up for this to work.  
To get the blendshapes' index, find it in the editor. Right-click and Copy the 'Property Path'. Paste it somewhere and use the number in the short string as index.


```csharp
public class IKEyeDirections : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[MAX_BLEND_VALUE](./expressxr.experimentation.eyetracking.ikeyedirections.max_blend_value.md)|Defines the maximum value of a bend shape key.|

