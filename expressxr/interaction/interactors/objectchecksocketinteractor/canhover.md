# ObjectCheckSocketInteractor.CanHover(IXRHoverInteractable)

Method in [ObjectCheckSocketInteractor](./expressxr.interaction.interactors.objectchecksocketinteractor.md)

## Summary


Determines if a `XRGrabInteractable` can hover, i.e. is considered a valid target.
Can be overwritten, but `base.CanHover(interactable)` should be called to ensure correct behavior.


```csharp
public override bool CanHover(IXRHoverInteractable interactable);
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.XR.Interaction.Toolkit.Interactables.IXRHoverInteractable` interactable|Interactable hovering.|

## Returns

If the interactable can hover.

