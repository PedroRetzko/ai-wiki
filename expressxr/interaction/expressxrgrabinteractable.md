# ExPresSXRGrabInteractable

Class in [ExPresSXR.Interaction](./expressxr.interaction.md)

Inherits from `UnityEngine.XR.Interaction.Toolkit.Interactables.XRGrabInteractable`

## Summary


Acts as a wrapper for allowing XRGrabInteractables to be scaled while being held. 
This will **not** scale the GameObject itself but all of it's children. Scaling will be applied to the children using their initial scale.


```csharp
public class ExPresSXRGrabInteractable : UnityEngine.XR.Interaction.Toolkit.Interactables.XRGrabInteractable
```

## Fields

|Name|Description|
|:---|:---|
|[OnGrabAllowed](./expressxr.interaction.expressxrgrabinteractable.ongraballowed.md)|Emitted when a grab is allowed.|
|[OnGrabDenied](./expressxr.interaction.expressxrgrabinteractable.ongrabdenied.md)|Emitted when a grab is denied.|
|[OnGrabReleased](./expressxr.interaction.expressxrgrabinteractable.ongrabreleased.md)|Emitted when a grab is ended.|
|[OnGrabStarted](./expressxr.interaction.expressxrgrabinteractable.ongrabstarted.md)|Emitted when a grab is started.|
|[OnScaleReset](./expressxr.interaction.expressxrgrabinteractable.onscalereset.md)|Emitted when the scale of this interactable is reset.|

## Methods

|Name|Description|
|:---|:---|
|[GetAttachTransform(IXRInteractor)](./expressxr.interaction.expressxrgrabinteractable.getattachtransform.md)|Return the attach transform for the interactor. If the interactor is a SocketInteractor and a `_customSocketAttach` is set, it is returned.|
|[HideFromPlayerForDuration(float)](./expressxr.interaction.expressxrgrabinteractable.hidefromplayerforduration.md)|Disables all visuals during which grabbing is prevented.|
|[IsSelectableBy(IXRSelectInteractor)](./expressxr.interaction.expressxrgrabinteractable.isselectableby.md)|Denies selection of direct and ray interactors if grabbing is not allowed, emitting the respective events.|
|[ResetScale()](./expressxr.interaction.expressxrgrabinteractable.resetscale.md)|Resets the scale of all (scaled) children to 1.0f|

## Properties

|Name|Description|
|:---|:---|
|[AllowGrab](./expressxr.interaction.expressxrgrabinteractable.allowgrab.md)|If false, denies interactions with ray and direct interactors. Can be used to enable interaction after a certain stage or disable it later.|
|[CustomSocketAttach](./expressxr.interaction.expressxrgrabinteractable.customsocketattach.md)|Custom attach used for socket interactors.|
|[HasScaleSpeedOverride](./expressxr.interaction.expressxrgrabinteractable.hasscalespeedoverride.md)|If the interactable has a speed scale override.|
|[InitialScales](./expressxr.interaction.expressxrgrabinteractable.initialscales.md)|The initial scales of the object in `_scaledChildren`. Only available at runtime.|
|[MaxScaleFactor](./expressxr.interaction.expressxrgrabinteractable.maxscalefactor.md)|Maximal scale possible, negative values are considered unbound.|
|[MinScaleFactor](./expressxr.interaction.expressxrgrabinteractable.minscalefactor.md)|Minimal scale possible, negative values are considered unbound.|
|[Scalable](./expressxr.interaction.expressxrgrabinteractable.scalable.md)|If scaling is possible, that if the ScaleRange is greater than zero.|
|[ScaleAllChildren](./expressxr.interaction.expressxrgrabinteractable.scaleallchildren.md)|If all children should be scaled or only those set as `scaledChildren` via the editor.|
|[ScaledChildren](./expressxr.interaction.expressxrgrabinteractable.scaledchildren.md)|Children affected by scaling. Setting this value during runtime will use the current scales as initial scale.|
|[ScaleFactor](./expressxr.interaction.expressxrgrabinteractable.scalefactor.md)|The current scale to the children, relative to their initial scale.|
|[ScaleRange](./expressxr.interaction.expressxrgrabinteractable.scalerange.md)|Range of scaling. If either the min or max scale is set. Else infinity will be returned.|
|[ScaleSpeedOverride](./expressxr.interaction.expressxrgrabinteractable.scalespeedoverride.md)|Override to the scale speed of the `ScalingRayInteractor` or `ScalingDirectInteractor`.  It is recommended to change the scale speed in the interactors themselves and use this override sparingly!|
|[TreatNearFarAsGrab](./expressxr.interaction.expressxrgrabinteractable.treatnearfarasgrab.md)|If enabled allows NearFarInteractors to be treats as valid Direct Interactor. It is recommended to set the max interaction distance to the size of near interaction volume, as we can not differentiate hovers from it and the ray.|

