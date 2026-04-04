# BaseButton.ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase)

Method in [BaseButton](./expressxr.interaction.basebutton.md)

## Summary


Processes the interactor to detect button interactions.
Can be overwritten further, but requires a `base.ProcessInteractable(updatePhase);` call at the beginning.


```csharp
public override void ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase updatePhase)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.XR.Interaction.Toolkit.XRInteractionUpdateOrder.UpdatePhase` updatePhase|How/When the Interactor is updated|

