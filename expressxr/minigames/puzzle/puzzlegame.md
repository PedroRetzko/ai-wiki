# PuzzleGame

Class in [ExPresSXR.Minigames.Puzzle](./expressxr.minigames.puzzle.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


The main logic of a socket-based puzzle game.


```csharp
public class PuzzleGame : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_FIELD_HEIGHT](./expressxr.minigames.puzzle.puzzlegame.default_field_height.md)|Default height of the puzzle (in tiles).|
|[DEFAULT_FIELD_WIDTH](./expressxr.minigames.puzzle.puzzlegame.default_field_width.md)|Default width of the puzzle (in tiles).|
|[OnCompleted](./expressxr.minigames.puzzle.puzzlegame.oncompleted.md)|Emitted when the puzzle was completed.|
|[OnPieceSubmitted](./expressxr.minigames.puzzle.puzzlegame.onpiecesubmitted.md)|Emitted when a piece is submitted, providing its index.|
|[OnScoreChanged](./expressxr.minigames.puzzle.puzzlegame.onscorechanged.md)|Emitted when the score changes (i.e. a piece is submitted), providing the score.|
|[OnStarted](./expressxr.minigames.puzzle.puzzlegame.onstarted.md)|Emitted when the puzzle was started.|

## Methods

|Name|Description|
|:---|:---|
|[EndGame()](./expressxr.minigames.puzzle.puzzlegame.endgame.md)|Stops the game.|
|[GetUnsubmittedPieceAt(int)](./expressxr.minigames.puzzle.puzzlegame.getunsubmittedpieceat.md)|Returns the piece prefab if the provided index is valid and the piece was unsubmitted.|
|[IdxToBoardPos(int)](./expressxr.minigames.puzzle.puzzlegame.idxtoboardpos.md)|Converts a puzzle piece idx to a board position (Vector2).|
|[InstantiatePieceInSocket(int,PutBackSocketInteractor)](./expressxr.minigames.puzzle.puzzlegame.instantiatepieceinsocket.md)|Instantiates the puzzle piece with the provided id in the socket.|
|[ResetPuzzle()](./expressxr.minigames.puzzle.puzzlegame.resetpuzzle.md)|Resets the progress of the puzzle. Pieces must be cleaned up manually.|
|[StartGame()](./expressxr.minigames.puzzle.puzzlegame.startgame.md)|Starts the game.|

## Properties

|Name|Description|
|:---|:---|
|[CurrentScore](./expressxr.minigames.puzzle.puzzlegame.currentscore.md)|The current score of the puzzle.|
|[NumCompleted](./expressxr.minigames.puzzle.puzzlegame.numcompleted.md)|Current number of submitted pieces.|
|[NumPieces](./expressxr.minigames.puzzle.puzzlegame.numpieces.md)|Number of pieces in the puzzle.|
|[NumUnsubmittedPieces](./expressxr.minigames.puzzle.puzzlegame.numunsubmittedpieces.md)|Number of unsubmitted pieces.|
|[PieceSubmitted](./expressxr.minigames.puzzle.puzzlegame.piecesubmitted.md)|Boolean list which pieces were submitted.|
|[SpeedBonusPrefix](./expressxr.minigames.puzzle.puzzlegame.speedbonusprefix.md)|Bonus prefix added to the ScoreNumbers when a speed bonus is granted.|

