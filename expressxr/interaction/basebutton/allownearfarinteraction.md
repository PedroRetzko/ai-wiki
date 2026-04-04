# BaseButton.AllowNearFarInteraction

Property in [BaseButton](./expressxr.interaction.basebutton.md)

## Summary


If enabled allows NearFarInteractors to be treates as valid Direct Interactor.
It is recommended to set the max interaction distance to the size of near interaction volume,
as we can not differentiate hovers from it and the ray.


```csharp
public bool AllowNearFarInteraction { get; set; }
```

