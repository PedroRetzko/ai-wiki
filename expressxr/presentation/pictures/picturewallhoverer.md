# PictureWallHoverer

Class in [ExPresSXR.Presentation.Pictures](./expressxr.presentation.pictures.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Implements a group of pictures showing a description for the last one hovered over. 


```csharp
public class PictureWallHoverer : MonoBehaviour, IPointerEnterHandler, IPointerExitHandler
```

## Fields

|Name|Description|
|:---|:---|
|[OnHoverEnter](./expressxr.presentation.pictures.picturewallhoverer.onhoverenter.md)|Emitted when a pointer enters the bounds of this UI element.|
|[OnHoverExit](./expressxr.presentation.pictures.picturewallhoverer.onhoverexit.md)|Emitted when a pointer exits the bounds of this UI element.|

## Methods

|Name|Description|
|:---|:---|
|[OnPointerEnter(PointerEventData)](./expressxr.presentation.pictures.picturewallhoverer.onpointerenter.md)|Detects Ui interactions to emit the OnHoverEnter-event. Automatically called when a pointer (Ray, Poke, Mouse, ...) enters this element.|
|[OnPointerExit(PointerEventData)](./expressxr.presentation.pictures.picturewallhoverer.onpointerexit.md)|Detects Ui interactions to emit the OnHoverExit-event. Automatically called when a pointer (Ray, Poke, Mouse, ...) exits this element.|
|[SetImageColorAlpha01(float)](./expressxr.presentation.pictures.picturewallhoverer.setimagecoloralpha01.md)|Sets the alpha value of the hover image, clamped between 0.0f and 1.0f.|
|[SetImageOpaque()](./expressxr.presentation.pictures.picturewallhoverer.setimageopaque.md)|Makes the hover image fully opaque.|
|[SetImageTransparent()](./expressxr.presentation.pictures.picturewallhoverer.setimagetransparent.md)|Makes the hover image fully transparent.|

