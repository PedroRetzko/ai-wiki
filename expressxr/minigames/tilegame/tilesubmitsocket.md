# TileSubmitSocket

Class in [ExPresSXR.Minigames.TileGame](./expressxr.minigames.tilegame.md)

Inherits from [`HighlightableSocketInteractor`](./expressxr.interaction.interactors.highlightablesocketinteractor.md)

## Summary


Socket representing a slot in the board snapping TileVisuals certain rotations. For the tile game 4 steps = 90 degrees.


```csharp
public class TileSubmitSocket : HighlightableSocketInteractor
```

## Classes

|Name|Description|
|:---|:---|
|[BoardSubmitContext](./expressxr.minigames.tilegame.tilesubmitsocket.boardsubmitcontext.md)|Combines the tile visuals and board position of a tile submission.|

## Fields

|Name|Description|
|:---|:---|
|[OnRotationSnapped](./expressxr.minigames.tilegame.tilesubmitsocket.onrotationsnapped.md)|Emitted when an interactable is submitted with the snapped rotation.|
|[OnSubmitted](./expressxr.minigames.tilegame.tilesubmitsocket.onsubmitted.md)|Emitted when an interactable is submitted.|
|[OnTileSubmitted](./expressxr.minigames.tilegame.tilesubmitsocket.ontilesubmitted.md)|Emitted when an interactable is submitted with the tile data and the board position as BoardSubmitContext.|

## Methods

|Name|Description|
|:---|:---|
|[CanHover(IXRHoverInteractable)](./expressxr.minigames.tilegame.tilesubmitsocket.canhover.md)|Determines if a `XRGrabInteractable` can hover, i.e. is considered a valid target. Can be overwritten, but `base.CanHover(interactable)` should be called to ensure correct behavior.|
|[CanSelect(IXRSelectInteractable)](./expressxr.minigames.tilegame.tilesubmitsocket.canselect.md)|Determines if a `XRGrabInteractable` can be selected, i.e. is considered a valid target. Can be overwritten, but `base.CanSelect(interactable)` should be called to ensure correct behavior.|
|[ClearSelection()](./expressxr.minigames.tilegame.tilesubmitsocket.clearselection.md)|Clears the current selected interactable, destroying it.|
|[DisplayScore(ScoreResults,AreaDescription[])](./expressxr.minigames.tilegame.tilesubmitsocket.displayscore.md)|Displays the provided score in the tile, showing the score for each direction slightly delayed.|

## Properties

|Name|Description|
|:---|:---|
|[BoardPos](./expressxr.minigames.tilegame.tilesubmitsocket.boardpos.md)|Position of this socket on the board.|
|[SnapAngle](./expressxr.minigames.tilegame.tilesubmitsocket.snapangle.md)|Size of a step in degrees.|

