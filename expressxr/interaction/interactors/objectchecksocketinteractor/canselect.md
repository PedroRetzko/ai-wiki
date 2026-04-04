# ObjectCheckSocketInteractor.CanSelect(IXRSelectInteractable)

Method in [ObjectCheckSocketInteractor](./expressxr.interaction.interactors.objectchecksocketinteractor.md)

## Summary


Determines if a `XRGrabInteractable` can be selected, i.e. is considered a valid target.
Can be overwritten, but `base.CanSelect(interactable)` should be called to ensure correct behavior.


```csharp
public override bool CanSelect(IXRSelectInteractable interactable);
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.XR.Interaction.Toolkit.Interactables.IXRSelectInteractable` interactable|Interactable selecting|

## Returns

If the interactable can select.

