# BowString

Class in [ExPresSXR.Minigames.Archery.Bow](./expressxr.minigames.archery.bow.md)

Inherits from `UnityEngine.XR.Interaction.Toolkit.Interactables.XRBaseInteractable`

## Summary


An interactable that can be grabbed that will visualized a bowstring.
It will calculate the strength the bow will be drawn (linear between two points) and visualize it via a LineRenderer.


```csharp
public class BowString : XRBaseInteractable
```

## Fields

|Name|Description|
|:---|:---|
|[OnStringReleased](./expressxr.minigames.archery.bow.bowstring.onstringreleased.md)|Emitted when the string is released.|

## Methods

|Name|Description|
|:---|:---|
|[ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase)](./expressxr.minigames.archery.bow.bowstring.processinteractable.md)|Update the current pullStrength and visuals of the bow string.|

## Properties

|Name|Description|
|:---|:---|
|[AutoShot](./expressxr.minigames.archery.bow.bowstring.autoshot.md)|Will shoot arrows automatically. For debugging.|
|[PullStrength](./expressxr.minigames.archery.bow.bowstring.pullstrength.md)|Current pull strength. For debugging.|

