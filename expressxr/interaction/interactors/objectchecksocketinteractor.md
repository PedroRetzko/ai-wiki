# ObjectCheckSocketInteractor

Class in [ExPresSXR.Interaction.Interactors](./expressxr.interaction.interactors.md)

Inherits from [`HighlightableSocketInteractor`](./expressxr.interaction.interactors.highlightablesocketinteractor.md)

## Summary


An Expansion of the `HighlightableSocketInteractor` to restrict access to a single GameObject specified by `targetObject`.
This allows to check if a special Object was placed in the socket using the `OnSelectEntered`-Event.


```csharp
public class ObjectCheckSocketInteractor : HighlightableSocketInteractor
```

## Methods

|Name|Description|
|:---|:---|
|[CanHover(IXRHoverInteractable)](./expressxr.interaction.interactors.objectchecksocketinteractor.canhover.md)|Determines if a `XRGrabInteractable` can hover, i.e. is considered a valid target. Can be overwritten, but `base.CanHover(interactable)` should be called to ensure correct behavior.|
|[CanSelect(IXRSelectInteractable)](./expressxr.interaction.interactors.objectchecksocketinteractor.canselect.md)|Determines if a `XRGrabInteractable` can be selected, i.e. is considered a valid target. Can be overwritten, but `base.CanSelect(interactable)` should be called to ensure correct behavior.|

## Properties

|Name|Description|
|:---|:---|
|[TargetObject](./expressxr.interaction.interactors.objectchecksocketinteractor.targetobject.md)|Object the socket accepts.|

