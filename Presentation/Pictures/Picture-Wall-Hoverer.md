# Picture Wall Hoverer

*class in ExPresSXR.Presentation.Pictures / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

This Script detects a when a pointer (Ray, Poke, Mouse, ...) enters the UI element attached to it. It also provides the option to control the alpha value of the color of an Image-Component. Using this one can create a wall of pictures that show a border around them when pointed towards as well as information about the picture.  
For an example check out the minigame room from the example scenes and the "Picture Wall Hoverer" prefab.

## Members

### Editor Properties

- `Image _hoverImage`: Image that can be manipulated when hovering using the `SetImage...`-functions.
- `bool _emitHoverExitInitially`: Emit the OnHoverExit()-event initially to make sure the initial state is set. Default: `true`

### Public Methods

- `void SetImageOpaque(string title)`: Makes the hover image fully opaque.
- `void SetImageTransparent()`: Makes the hover image fully transparent.
- `void SetImageColorAlpha01(float alpha)`: Sets the alpha value of the hover image, clamped between 0.0f and 1.0f.
- `void OnPointerEnter(PointerEventData eventData)`: Detects Ui interactions to emit the OnHoverEnter-event. Automatically called when a pointer (Ray, Poke, Mouse, ...) enters this element.
- `void OnPointerExit(PointerEventData eventData)`: Detects Ui interactions to emit the OnHoverExit-event. Automatically called when a pointer (Ray, Poke, Mouse, ...) exits this element.

### Events

- `OnHoverEnter`: Emitted when a pointer enters the bounds of this UI element.
- `OnHoverExit`: Emitted when a pointer exits the bounds of this UI element.