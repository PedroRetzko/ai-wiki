# ScoreManager

Class in [ExPresSXR.Minigames.Archery.GameLogic](./expressxr.minigames.archery.gamelogic.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Implements the basic logic of an arrow game, starting the timer, registering the score managers and starting the spawners.  
The score can be increase or decreased using the respective functions. To further handle how values are processed, you can choose how a score increase should be handled.
This makes it possible to visualize hitting a target in multiple different ways simultaneously, i.e. count its points and count the hits.


```csharp
public class ScoreManager : MonoBehaviour
```

## Enums

|Name|Description|
|:---|:---|
|[ScoreDeltaHandling](./expressxr.minigames.archery.gamelogic.scoremanager.scoredeltahandling.md)|Describes how a score delta is handled. If the processed value is added/subtracted depends on the function called (increase vs decrease).|

## Fields

|Name|Description|
|:---|:---|
|[GlobalScoreManagers](./expressxr.minigames.archery.gamelogic.scoremanager.globalscoremanagers.md)|Unique set of ScoreManagers accessible from a global scope. To add a score manager, set '_registerAsGlobal' of the respective component to true.|

## Methods

|Name|Description|
|:---|:---|
|[AlterScore(bool)](./expressxr.minigames.archery.gamelogic.scoremanager.alterscore-1.md)|Increases or decreases the score by the default step size.|
|[AlterScore(int,bool)](./expressxr.minigames.archery.gamelogic.scoremanager.alterscore-2.md)|Increases or decreases the score by the provided step size.|
|[DecreaseScore()](./expressxr.minigames.archery.gamelogic.scoremanager.decreasescore-1.md)|Decrease the score by the default amount.|
|[DecreaseScore(int)](./expressxr.minigames.archery.gamelogic.scoremanager.decreasescore-2.md)|Decrease the score by the provided amount.|
|[HandleScoreDelta(int,ScoreDeltaHandling)](./expressxr.minigames.archery.gamelogic.scoremanager.handlescoredelta.md)|Processes a raw value according to the rules of the provided ScoreDeltaHandling.|
|[IncreaseScore()](./expressxr.minigames.archery.gamelogic.scoremanager.increasescore-1.md)|Increase the score by the default amount.|
|[IncreaseScore(int)](./expressxr.minigames.archery.gamelogic.scoremanager.increasescore-2.md)|Increase the score by the provided amount.|
|[MergeWithGlobalManagers(ScoreManager)](./expressxr.minigames.archery.gamelogic.scoremanager.mergewithglobalmanagers-1.md)|Combines a singe ScoreManager with the GlobalScoreManagers, returning a list without duplicates.|
|[MergeWithGlobalManagers(IEnumerable<ScoreManager>)](./expressxr.minigames.archery.gamelogic.scoremanager.mergewithglobalmanagers-2.md)|Combines ScoreManagers with the GlobalScoreManagers, returning a list without duplicates.|
|[RegisterScoreMangerGlobally(ScoreManager)](./expressxr.minigames.archery.gamelogic.scoremanager.registerscoremangerglobally.md)|Registers a ScoreManager to be globally accessible.|
|[ResetScore()](./expressxr.minigames.archery.gamelogic.scoremanager.resetscore.md)|Resets the score back to zero.|
|[UnregisterScoreMangerGlobally(ScoreManager)](./expressxr.minigames.archery.gamelogic.scoremanager.unregisterscoremangerglobally.md)|Unregisters a ScoreManager from being globally accessible.|

## Properties

|Name|Description|
|:---|:---|
|[Score](./expressxr.minigames.archery.gamelogic.scoremanager.score.md)|Current score displayed.|

