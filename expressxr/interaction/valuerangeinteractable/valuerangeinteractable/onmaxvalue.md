# ValueRangeInteractable.OnMaxValue

Field in [ValueRangeInteractable\<T, U, V\>](./expressxr.interaction.valuerangeinteractable.valuerangeinteractable.md)

## Summary


Emitted when the current value is changed to a maximal value of the range.

Be careful when using this event without snapping enabled as can get called multiple times while grabbing.
A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.


```csharp
public UnityEvent<V> OnMaxValue;
```

