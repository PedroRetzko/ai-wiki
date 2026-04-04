# BaseButton.ColliderSize

Property in [BaseButton](./expressxr.interaction.basebutton.md)

## Summary


The Size of the box collider component of the `pushAnchor` that determines the area in which presses are detected. It should wrap around the objects in the `pushAnchor`.
A common source of error is if set to (0, 0, 0) no pressed will be detected.


```csharp
public Vector3 ColliderSize { get; set; }
```

