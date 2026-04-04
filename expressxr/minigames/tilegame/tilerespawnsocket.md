# TileRespawnSocket

Class in [ExPresSXR.Minigames.TileGame](./expressxr.minigames.tilegame.md)

Inherits from [`PutBackSocketInteractor`](./expressxr.interaction.interactors.putbacksocketinteractor.md)

## Summary


A special putback socket that respawns a new tile if the old one gets submitted.
New tiles are either one of the provided variants of a random one if none provided.


```csharp
public class TileRespawnSocket : PutBackSocketInteractor
```

## Fields

|Name|Description|
|:---|:---|
|[OnRespawned](./expressxr.minigames.tilegame.tilerespawnsocket.onrespawned.md)|Emitted when a tile is respawned.|

## Properties

|Name|Description|
|:---|:---|
|[Areas](./expressxr.minigames.tilegame.tilerespawnsocket.areas.md)|Areas used for tile randomization. Should be managed and set by the TileGame.|
|[HasRespawnVariants](./expressxr.minigames.tilegame.tilerespawnsocket.hasrespawnvariants.md)|If new tiles are spawned from variants of the default TileVisuals.|

