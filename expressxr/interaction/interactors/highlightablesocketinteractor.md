# HighlightableSocketInteractor

Class in [ExPresSXR.Interaction.Interactors](./expressxr.interaction.interactors.md)

Inherits from `UnityEngine.XR.Interaction.Toolkit.Interactors.XRSocketInteractor`

## Summary


A SocketInteractor can shows a visual queue (`highlighterObject`) where the interactable area is of nothing is in the socket.

The visual queue can be scaled automatically if `useColliderSizeAsScale` is set to true and it **this** `SocketInteractor` 
has a `SphereCollider`- or `BoxCollider`-Component.
If not the size can be set by modifying `highlighterScale`.

Make sure the `highlighterObject` does **not** have a Collider, only a `Mesh` and `MeshRenderer`.


```csharp
public class HighlightableSocketInteractor : XRSocketInteractor
```

## Methods

|Name|Description|
|:---|:---|
|[CanSetHighlighterScaleWithCollider()](./expressxr.interaction.interactors.highlightablesocketinteractor.cansethighlighterscalewithcollider.md)|If this component has either a Sphere-, Box- or CapsuleCollider and this `HighlighterScale` can be set automatically.|
|[SetHighlighterVisible(bool)](./expressxr.interaction.interactors.highlightablesocketinteractor.sethighlightervisible.md)|Sets the visibility of the highlighter.|

## Properties

|Name|Description|
|:---|:---|
|[HighlighterObject](./expressxr.interaction.interactors.highlightablesocketinteractor.highlighterobject.md)|The highlighter shown when no object is in the socket.|
|[HighlighterScale](./expressxr.interaction.interactors.highlightablesocketinteractor.highlighterscale.md)|The scale of the highlighterObject.|
|[ShowHighlighter](./expressxr.interaction.interactors.highlightablesocketinteractor.showhighlighter.md)|If the highlighter object should be shown when no object is in the socket.|
|[UseColliderSizeAsScale](./expressxr.interaction.interactors.highlightablesocketinteractor.usecollidersizeasscale.md)|Controls the scale of the provided highlighter by the scale of the sockets collider.|

