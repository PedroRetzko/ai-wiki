# PutBackSocketInteractor

Class in [ExPresSXR.Interaction.Interactors](./expressxr.interaction.interactors.md)

Inherits from [`HighlightableSocketInteractor`](./expressxr.interaction.interactors.highlightablesocketinteractor.md)

## Summary


An Expansion of the `HighlightableSocketInteractor` to restrict access to a single GameObject an instance of the `putBackPrefab`.
After a certain amount of time outside the interactor and *not* being held or selected elsewhere, the object will be snap back to this socket.  

The `putBackPrefab` will be automatically be instanced. If it does not have a `XRGrabInteractable`-Component and `allowNonInteractables` is `true`
it will be instanced at the attach point of the socket but won't be able to be interacted with.
If the component is missing and the non-interactables are disallowed the `putBackPrefab` will be set to `null`.  

If the socket does not hold an object, it will be disabled.  

The socket and `putBackPrefab` can be controlled by an Exhibition Display or any other component by setting `externallyControlled` to `true`.
This will lock "PutBack" section of the sockets editor, as it is controlled elsewhere.


```csharp
public class PutBackSocketInteractor : HighlightableSocketInteractor
```

## Fields

|Name|Description|
|:---|:---|
|[OnPutBack](./expressxr.interaction.interactors.putbacksocketinteractor.onputback.md)|Emitted once an interactable has been put back automatically, but not by placing it back into the socket manually.|

## Methods

|Name|Description|
|:---|:---|
|[ArePutBackReferencesValid()](./expressxr.interaction.interactors.putbacksocketinteractor.areputbackreferencesvalid.md)|Checks if all references derived from the putBackPrefab are valid.|
|[CanHover(IXRHoverInteractable)](./expressxr.interaction.interactors.putbacksocketinteractor.canhover.md)|Determines if a `XRGrabInteractable` can hover, i.e. is considered a valid target. Can be overwritten, but `base.CanHover(interactable)` should be called to ensure correct behavior.|
|[CanSelect(IXRSelectInteractable)](./expressxr.interaction.interactors.putbacksocketinteractor.canselect.md)|Determines if a `XRGrabInteractable` can be selected, i.e. is considered a valid target. Can be overwritten, but `base.CanSelect(interactable)` should be called to ensure correct behavior.|
|[ForceClearPutBackInteractable()](./expressxr.interaction.interactors.putbacksocketinteractor.forceclearputbackinteractable.md)|Forces the deletion of the putback interactable instance.|
|[UpdatePutbackAttachCompensation()](./expressxr.interaction.interactors.putbacksocketinteractor.updateputbackattachcompensation.md)|Used internally to update the attach compensation.|
|[UpdatePutBackObject(bool)](./expressxr.interaction.interactors.putbacksocketinteractor.updateputbackobject.md)|Updates the `putBackPrefab` by destroying and creating instances, adding/removing listeners and de-/selecting the interactable.  Will be automatically called when setting `putBackPrefab`.|

## Properties

|Name|Description|
|:---|:---|
|[AllowNonInteractables](./expressxr.interaction.interactors.putbacksocketinteractor.allownoninteractables.md)|If enabled GameObjects without an `XRGrabInteractable`-Component will be allowed to be set as `putBackPrefab`. Otherwise the provided prefab will be set to null.|
|[CompensateInteractableAttach](./expressxr.interaction.interactors.putbacksocketinteractor.compensateinteractableattach.md)|Compensates the attach off set of the putback interactable. Makes placing interactables with an attach easier but requires an attach transform to be set.|
|[DestroyIfNotSelecting](./expressxr.interaction.interactors.putbacksocketinteractor.destroyifnotselecting.md)|Destroys the PutbackObject if it gets removed even if the socket is currently not selecting it.|
|[DisableRetainTransformParent](./expressxr.interaction.interactors.putbacksocketinteractor.disableretaintransformparent.md)|Will set the 'Retain Parent Transform' property of the interactable to false to disable a warning regarding it.|
|[ExternallyControlled](./expressxr.interaction.interactors.putbacksocketinteractor.externallycontrolled.md)|Hidden in the editor! Used to disable certain fields in the editor when controlled by an Exhibition Display.|
|[OmitInitialSelectEnterEvent](./expressxr.interaction.interactors.putbacksocketinteractor.omitinitialselectenterevent.md)|Prevents emitting the initial OnSelectEnter event after the socket is activated.|
|[OmitInitialSelectExitEvent](./expressxr.interaction.interactors.putbacksocketinteractor.omitinitialselectexitevent.md)|Prevents emitting the initial OnSelectExit event after the socket is activated.|
|[PutBackInteractable](./expressxr.interaction.interactors.putbacksocketinteractor.putbackinteractable.md)|The current interactable of the putBackPrefab. Can not be changed via the editor.  May be null if the `putBackPrefab` has no `XRBaseInteractable`-Component and `allowNonInteractables` is true.|
|[PutBackObjectInstance](./expressxr.interaction.interactors.putbacksocketinteractor.putbackobjectinstance.md)|The current instance of the putBackPrefab. Can not be changed via the editor.|
|[PutBackPrefab](./expressxr.interaction.interactors.putbacksocketinteractor.putbackprefab.md)|The prefab that is displayed at the socket. Will automatically create an instance of the prefab and update the references.|
|[PutBackTime](./expressxr.interaction.interactors.putbacksocketinteractor.putbacktime.md)|The duration in seconds how long the put back object can be unselected outside the socket until being snapped back to the socket.  If less or equal to 0, the object will snap back instantaneous.|

