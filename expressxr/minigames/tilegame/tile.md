# Tile

Class in [ExPresSXR.Minigames.TileGame](./expressxr.minigames.tilegame.md)

Inherits from `System.Object`

## Summary


Represents a tile of the game.
The edges of a tile are programmatically represented by Vector2Ints with a length of 1 and (0, 0) for the center area.  


```csharp
public class Tile
```

## Constructors

|Name|Description|
|:---|:---|
|[Tile(int,int,int,int,int,int)](./expressxr.minigames.tilegame.tile..ctor-2.md)|Creates a new tile with the provided area types or the a random one if invalid.|
|[Tile(int,int)](./expressxr.minigames.tilegame.tile..ctor-1.md)|Creates a new tile with a random area type or the provided `ìd` one if valid.|

## Fields

|Name|Description|
|:---|:---|
|[CenterAreaId](./expressxr.minigames.tilegame.tile.centerareaid.md)|Area type of the center area.|
|[DownAreaId](./expressxr.minigames.tilegame.tile.downareaid.md)|Area type of the down area.|
|[EMPTY_TILE_ROW](./expressxr.minigames.tilegame.tile.empty_tile_row.md)|String representation of a row of an empty tile.|
|[LeftAreaId](./expressxr.minigames.tilegame.tile.leftareaid.md)|Area type of the left area.|
|[RightAreaId](./expressxr.minigames.tilegame.tile.rightareaid.md)|Area type of the right area.|
|[TILE_ROW_SPACER](./expressxr.minigames.tilegame.tile.tile_row_spacer.md)|String representation of the spacer rows of a tile.|
|[UpAreaId](./expressxr.minigames.tilegame.tile.upareaid.md)|Area type of the up area.|

## Methods

|Name|Description|
|:---|:---|
|[AreaConnectionExists(Vector2Int,Vector2Int)](./expressxr.minigames.tilegame.tile.areaconnectionexists.md)|Checks if the edges (or areas) of this tile are connected via a continuous area. This is the case if they share a corner, are connected|
|[DirectionToAreaId(Vector2Int)](./expressxr.minigames.tilegame.tile.directiontoareaid.md)|Returns the area type for the direction.|
|[DoOpposingSidesMatch(Tile,Vector2Int)](./expressxr.minigames.tilegame.tile.doopposingsidesmatch.md)|Whether the this tile has the same areaId in one direction as the other tile in the other direction. Does not check if the tiles are actually touching on the board!|
|[GetAreaConnections(Vector2Int,bool)](./expressxr.minigames.tilegame.tile.getareaconnections.md)|Returns an array containing true if there is a connection from `dir` to the direction. The order of entries is: [center, up, down, left, right].|
|[Rotate(int)](./expressxr.minigames.tilegame.tile.rotate.md)|Rotates the tile data counterclockwise in steps of 90 degrees.|
|[RotateDegrees(float)](./expressxr.minigames.tilegame.tile.rotatedegrees.md)|Rotates the tile data clockwise rounding to steps of 90 degrees.|
|[ToString()](./expressxr.minigames.tilegame.tile.tostring.md)|Prints the tile as 3x3 character string.|
|[ToStringStringRow1()](./expressxr.minigames.tilegame.tile.tostringstringrow1.md)|Utility for printing the tile as three row string (row 1).|
|[ToStringStringRow2()](./expressxr.minigames.tilegame.tile.tostringstringrow2.md)|Utility for printing the tile as three row string (row 2).|
|[ToStringStringRow3()](./expressxr.minigames.tilegame.tile.tostringstringrow3.md)|Utility for printing the tile as three row string (row 3).|

