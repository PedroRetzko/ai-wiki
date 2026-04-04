# ScoreManager.HandleScoreDelta(int,ScoreDeltaHandling)

Method in [ScoreManager](./expressxr.minigames.archery.gamelogic.scoremanager.md)

## Summary


Processes a raw value according to the rules of the provided ScoreDeltaHandling.


```csharp
public static int HandleScoreDelta(int scoreDelta, ScoreDeltaHandling handling)
```

## Parameters

|Name|Description|
|:---|:---|
|`int` scoreDelta|Raw score delta value.|
|[ExPresSXR.Minigames.Archery.GameLogic.ScoreManager.ScoreDeltaHandling](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.md) handling|How the value should be processed.|

## Returns

Modified value according to ScoreDeltaHandling.

