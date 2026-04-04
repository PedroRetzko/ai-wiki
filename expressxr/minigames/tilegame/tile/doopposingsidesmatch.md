# Tile.DoOpposingSidesMatch(Tile,Vector2Int)

Method in [Tile](./expressxr.minigames.tilegame.tile.md)

## Summary


Whether the this tile has the same areaId in one direction as the other tile in the other direction.
Does not check if the tiles are actually touching on the board!


```csharp
public bool DoOpposingSidesMatch(Tile other, Vector2Int checkDir)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Minigames.TileGame.Tile](./expressxr.minigames.tilegame.tile.md) other|Tile to check the connection to.|
|`UnityEngine.Vector2Int` checkDir|Direction to check in.|

## Returns

If the tiles area adjacently connected.

