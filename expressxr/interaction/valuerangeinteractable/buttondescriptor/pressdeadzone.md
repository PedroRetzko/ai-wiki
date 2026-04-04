# ButtonDescriptor.PressDeadzone

Property in [ButtonDescriptor](./expressxr.interaction.valuerangeinteractable.buttondescriptor.md)

## Summary


Deadzone around the press threshold in BOTH directions to avoid rapid pressing/releasing.
If the deadzone expands beyond 0.0f or 1.0f, it will be clamped and the press/release events will be fired at exactly 0.0f or 1.0f.


```csharp
public float PressDeadzone { get; set; }
```

