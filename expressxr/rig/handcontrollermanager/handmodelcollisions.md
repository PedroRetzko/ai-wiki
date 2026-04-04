# HandControllerManager.HandModelCollisions

Property in [HandControllerManager](./expressxr.rig.handcontrollermanager.md)

## Summary


Whether or not the hand models have collisions to push objects. They are disabled when hovering an object.
Does not affect collisions when teleporting, these are always disabled.
Change the TeleportInteractors AutoHandModel to the one with collision to enable them.


```csharp
public bool HandModelCollisions { get; set; }
```

