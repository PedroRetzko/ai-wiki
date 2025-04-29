# Auto Scroll Rect

*class in ExPresSXR.UI / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Manages a set of MapPoints controlling the behavior of MapPoints during TP-Mode.  

For controlling what is shown when the player is present and what not, use a PlayerDetector on the MapPoints themselves.  

**Attention:** Make sure that you correctly set the the height of your "Content"-GameObject so that it can fit everyting inside. If you don't do that, the scrolling will not work!  
You can check it by disabling the "Mask"-Component of the Viewport-GameObject.

## Members

### Editor Properties

- `bool _autoScrolling`: If enabled, the rect will scroll automatically.
- `ScrollDirection _scrollDirection`: Direction in which the Rect moves. Default: `ScrollDirection.Down`
- `float _scrollDuration`: Duration in seconds to scroll from the top to the bottom. Default: `15.0f`
- `float _initialWaitTime`: Time in seconds until scrolling starts after awake. Values below zero won't start scrolling. Zero starts scrolling instantaneously. Default: `-1.0f`
- `ScrollRect _scrollRect`: Reference to the scroll rect to be controlled.

### Pubic Methods

- `void ScrollUp()`: Starts scrolling up.
- `void ScrollDown()`: Starts scrolling down.
- `void ScrollToTop(bool keepScrolling = false)`: Scrolls to the top instantly. If `keepScrolling` is enabled, `_autoscrolling` will be disabled.
- `void ScrollToBottom(bool keepScrolling = false)`: Scrolls to the bottom instantly. If `keepScrolling` is enabled, `_autoscrolling` will be disabled.

## Events

- `UnityEvent<ScrollDirection> OnScrollStarted`: Event emitted when a scroll is started or the direction is changed.
- `OnScrollUpCompleted`: Emitted when the scroll stops at the top.
- `OnScrollDownCompleted`: Emitted when the scroll stops at the bottom.

## Enums

- `ScrollDirection`: Direction in which the rect is scrolled. The values reflect the delta direction: Up = 1 and Down = -1.