# AreaOfInterest

Class in [ExPresSXR.Experimentation.EyeTracking](./expressxr.experimentation.eyetracking.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Represents an area of interest that can be a target of an AreaOfInteresRay. Has an ID for identification. Requires a 'Collider'-Component.


```csharp
public class AreaOfInterest : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_AOI_LAYER](./expressxr.experimentation.eyetracking.areaofinterest.default_aoi_layer.md)|Default collision layer to be used.|

## Properties

|Name|Description|
|:---|:---|
|[AoiId](./expressxr.experimentation.eyetracking.areaofinterest.aoiid.md)|Identifier for the AOI. If empty will be set to a GUID with a `AOI_` prefix.|
|[AoiLayer](./expressxr.experimentation.eyetracking.areaofinterest.aoilayer.md)|Collision Layer to be used for determining AOI collisions. Should be the same as the GameObjects layer.|

