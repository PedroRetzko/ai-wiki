# ValueDescriptor.OnMaxValue

Field in [ValueDescriptor\<V\>](./expressxr.interaction.valuerangeinteractable.valuedescriptor.md)

## Summary


Emitted when the value is changed to a max value.

Be careful when using this event without snapping enabled as can get called multiple times while grabbing.
A threshold value modified (i.e.  <code>Float01ThresholdModifier</code> ) might be more appropriate in these cases.


```csharp
public UnityEvent<V> OnMaxValue;
```

