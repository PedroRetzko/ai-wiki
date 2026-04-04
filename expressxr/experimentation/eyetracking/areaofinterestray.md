# AreaOfInterestRay

Class in [ExPresSXR.Experimentation.EyeTracking](./expressxr.experimentation.eyetracking.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Casts a ray that can be used to detect 'AreaOfInterests'-Components, mostly used for EyeTracking but can be done with arbitrary Position- and Rotation-InputActions.

Supports bouncing (e.g. with Mirrors). The number of bounces is determined by '_numAOIBounces'. 
For objects to bounce they must be in the 'AreaOfInterestBouncer'-Layer and have an 'AreaOfInterestRayBouncer'-Component attached to them.


```csharp
public class AreaOfInterestRay : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[NO_AOI_DETECTED_ID](./expressxr.experimentation.eyetracking.areaofinterestray.no_aoi_detected_id.md)|AOI Id used when no hit is detected.|
|[OnFocussedAoiChanged](./expressxr.experimentation.eyetracking.areaofinterestray.onfocussedaoichanged.md)|Emitted when the focussed AOI changes.  Returns following values (in order): oldAOI, newAOI, focusDuration, newStartTime|

## Properties

|Name|Description|
|:---|:---|
|[AoiFocusDuration](./expressxr.experimentation.eyetracking.areaofinterestray.aoifocusduration.md)|Time the current aoi (or none) was focussed.|
|[AoiFocusStart](./expressxr.experimentation.eyetracking.areaofinterestray.aoifocusstart.md)|(UNIX) Start Time of the focus on an aoi.|
|[BounceTracePath](./expressxr.experimentation.eyetracking.areaofinterestray.bouncetracepath.md)|List of detected AOI positions including bounces on configured reflective surfaces. Begins with the eye position and ends on a AOI hit, if any.|
|[CurrentEyeDir](./expressxr.experimentation.eyetracking.areaofinterestray.currenteyedir.md)|Accessor for the current eye looking direction.|
|[CurrentEyePos](./expressxr.experimentation.eyetracking.areaofinterestray.currenteyepos.md)|Accessor for the current eye position.|
|[CurrentRaycastHit](./expressxr.experimentation.eyetracking.areaofinterestray.currentraycasthit.md)|The raycast on the focussed AOI or the last hit after bouncing|
|[FocusedAoiId](./expressxr.experimentation.eyetracking.areaofinterestray.focusedaoiid.md)|Currently focussed AOI id.|
|[HasAOIFocussed](./expressxr.experimentation.eyetracking.areaofinterestray.hasaoifocussed.md)|If an AOI is currently focussed.|

