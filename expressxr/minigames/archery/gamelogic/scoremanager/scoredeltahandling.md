# ScoreDeltaHandling

Enum in [ScoreManager](./expressxr.minigames.archery.gamelogic.scoremanager.md)

Inherits from `System.Enum`

## Summary


Describes how a score delta is handled.
If the processed value is added/subtracted depends on the function called (increase vs decrease).


```csharp
public enum ScoreDeltaHandling
{
    Raw,
    Absolute,
    Count,
    Ignore
}
```

## Members

|Name|Description|
|:---|:---|
|[Absolute](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.absolute.md)|Use absolute value, will always be positive.|
|[Count](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.count.md)|Use 1, disregarding the delta.|
|[Ignore](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.ignore.md)|Use 0.|
|[Raw](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.raw.md)|Use raw value, allowing negative deltas.|

