# AreaDiscoveryData

Class in [ExPresSXR.Minigames.TileGame](./expressxr.minigames.tilegame.md)

Inherits from `System.Object`

## Summary


Data asset combining relevant information used to discover adjacent tiles for the board game.


```csharp
public class AreaDiscoveryData
```

## Constructors

|Name|Description|
|:---|:---|
|[AreaDiscoveryData(int,Vector2Int,Vector2Int)](./expressxr.minigames.tilegame.areadiscoverydata..ctor.md)|Creates a new AreaDiscoveryData instance.|

## Fields

|Name|Description|
|:---|:---|
|[AreaId](./expressxr.minigames.tilegame.areadiscoverydata.areaid.md)|Area id used for adjacency.|
|[BoardSize](./expressxr.minigames.tilegame.areadiscoverydata.boardsize.md)|Board size used for validity checks.|
|[NumAreas](./expressxr.minigames.tilegame.areadiscoverydata.numareas.md)|Number of tiles found.|
|[NumTiles](./expressxr.minigames.tilegame.areadiscoverydata.numtiles.md)|Number of tiles found.|
|[Visited](./expressxr.minigames.tilegame.areadiscoverydata.visited.md)|keeps track of if a tile was visited.|

## Methods

|Name|Description|
|:---|:---|
|[IsDiscoverable(Vector2Int)](./expressxr.minigames.tilegame.areadiscoverydata.isdiscoverable.md)|Checks if the tile is valid in undiscovered.|
|[RecordTileVisit(Vector2Int)](./expressxr.minigames.tilegame.areadiscoverydata.recordtilevisit.md)|Records a visit of a new tile, increasing both NumTiles and NumAreas by 1.|
|[ToString()](./expressxr.minigames.tilegame.areadiscoverydata.tostring.md)|Prints the relevant information.|

