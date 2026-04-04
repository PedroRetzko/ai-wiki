# TileGame

Class in [ExPresSXR.Minigames.TileGame](./expressxr.minigames.tilegame.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


The main game logic for the tile game.


```csharp
public class TileGame : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_BOARD_HEIGHT](./expressxr.minigames.tilegame.tilegame.default_board_height.md)|Default height of the board.|
|[DEFAULT_BOARD_WIDTH](./expressxr.minigames.tilegame.tilegame.default_board_width.md)|Default width of the board.|
|[OnCompleted](./expressxr.minigames.tilegame.tilegame.oncompleted.md)|Emitted when the game was completed with the final score.|
|[OnScoreChanged](./expressxr.minigames.tilegame.tilegame.onscorechanged.md)|Emitted when the score changes with the score received.|
|[OnStarted](./expressxr.minigames.tilegame.tilegame.onstarted.md)|Emitted when the game is started.|
|[OnTileAdded](./expressxr.minigames.tilegame.tilegame.ontileadded.md)|Emitted when a tile is added, providing its location on the board.|

## Methods

|Name|Description|
|:---|:---|
|[AddTileAt(Tile,Vector2Int)](./expressxr.minigames.tilegame.tilegame.addtileat.md)|Adds a tile at the specified location.|
|[AddTileFromBoardSubmission(TileSubmitSocket.BoardSubmitContext)](./expressxr.minigames.tilegame.tilegame.addtilefromboardsubmission.md)|Adds a tile from a socket on the board.|
|[IsPosInBounds(Vector2Int)](./expressxr.minigames.tilegame.tilegame.isposinbounds.md)|Check if the position is a valid board position.|
|[IsTileOccupied(Vector2Int)](./expressxr.minigames.tilegame.tilegame.istileoccupied.md)|Check if the tile is occupied.|
|[IsValidBoardPosition(Vector2Int,Vector2Int)](./expressxr.minigames.tilegame.tilegame.isvalidboardposition.md)|Check if the position is a valid position for the provided board size.|
|[ToString()](./expressxr.minigames.tilegame.tilegame.tostring.md)|Prints the tiles of the board as string.|
|[UpdateAreasVisuals()](./expressxr.minigames.tilegame.tilegame.updateareasvisuals.md)|Updates the references to the available areas of the sockets creating new tiles.|

## Properties

|Name|Description|
|:---|:---|
|[BoardSize](./expressxr.minigames.tilegame.tilegame.boardsize.md)|Size of the board.|
|[BoardSocketsParent](./expressxr.minigames.tilegame.tilegame.boardsocketsparent.md)|Parent transform for creating new board sockets in.|
|[NumAreas](./expressxr.minigames.tilegame.tilegame.numareas.md)|Number of area types configured to the game.|
|[NumBoardSlots](./expressxr.minigames.tilegame.tilegame.numboardslots.md)|Number of slots on the board.|
|[PlacedTiles](./expressxr.minigames.tilegame.tilegame.placedtiles.md)|Number of placed tiles in the current game.|
|[ScoreCalculator](./expressxr.minigames.tilegame.tilegame.scorecalculator.md)|Optional Score calculator. If none is provided, a default score calculation is used.|
|[TileRespawnSockets](./expressxr.minigames.tilegame.tilegame.tilerespawnsockets.md)|Sockets for spawning new tiles after submitting one.|
|[TotalScore](./expressxr.minigames.tilegame.tilegame.totalscore.md)|Total score of the current game.|

