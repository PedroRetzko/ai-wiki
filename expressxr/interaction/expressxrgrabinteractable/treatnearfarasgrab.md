# ExPresSXRGrabInteractable.TreatNearFarAsGrab

Property in [ExPresSXRGrabInteractable](./expressxr.interaction.expressxrgrabinteractable.md)

## Summary


If enabled allows NearFarInteractors to be treats as valid Direct Interactor.
It is recommended to set the max interaction distance to the size of near interaction volume,
as we can not differentiate hovers from it and the ray.


```csharp
public bool TreatNearFarAsGrab { get; set; }
```

