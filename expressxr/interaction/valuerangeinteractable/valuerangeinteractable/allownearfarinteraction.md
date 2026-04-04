# ValueRangeInteractable.AllowNearFarInteraction

Property in [ValueRangeInteractable\<T, U, V\>](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.md)

## Summary


If enabled allows NearFarInteractors to be treats as valid Direct Interactor.
It is recommended to set the max interaction distance to the size of near interaction volume,
as we can not differentiate hovers from it and the ray.


```csharp
public bool AllowNearFarInteraction { get; set; }
```

