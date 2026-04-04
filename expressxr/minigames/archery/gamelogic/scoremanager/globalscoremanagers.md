# ScoreManager.GlobalScoreManagers

Field in [ScoreManager](./expressxr.minigames.archery.gamelogic.scoremanager.md)

## Summary


Unique set of ScoreManagers accessible from a global scope.
To add a score manager, set '_registerAsGlobal' of the respective component to true.


```csharp
public static readonly HashSet<ScoreManager> GlobalScoreManagers = new();
```

