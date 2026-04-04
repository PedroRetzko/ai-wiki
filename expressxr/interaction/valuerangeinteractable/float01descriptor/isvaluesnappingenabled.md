# Float01Descriptor.IsValueSnappingEnabled()

Method in [Float01Descriptor](./expressxr.interaction.valuerangeinteractable.float01descriptor.md)

## Summary


Allows checking if snapping is enabled and is used internally to emit the correct events.
This function must be implemented as snapping must be implemented individually. If no snapping will be performed, simply return false.


```csharp
public override bool IsValueSnappingEnabled();
```

## Returns

If snapping is enabled.

