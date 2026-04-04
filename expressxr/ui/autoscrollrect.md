# AutoScrollRect

Class in [ExPresSXR.UI](./expressxr.ui.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Manages a set of MapPoints controlling the behavior of MapPoints during TP-Mode.  

For controlling what is shown when the player is present and what not, use a PlayerDetector on the MapPoints themselves.  

**Attention:** Make sure that you correctly set the the height of your "Content"-GameObject so that it can fit everyting inside. If you don't do that, the scrolling will not work!  
You can check it by disabling the "Mask"-Component of the Viewport-GameObject.



```csharp
public class AutoScrollRect : MonoBehaviour
```

## Enums

|Name|Description|
|:---|:---|
|[ScrollDirection](./expressxr.ui.autoscrollrect.scrolldirection.md)|Scrolling direction when scrolling automatically.|

## Fields

|Name|Description|
|:---|:---|
|[OnScrollDownCompleted](./expressxr.ui.autoscrollrect.onscrolldowncompleted.md)|Emitted when the scroll stops at the bottom.|
|[OnScrollStarted](./expressxr.ui.autoscrollrect.onscrollstarted.md)|Event emitted when a scroll is started or the direction is changed.|
|[OnScrollUpCompleted](./expressxr.ui.autoscrollrect.onscrollupcompleted.md)|Emitted when the scroll stops at the top.|

## Methods

|Name|Description|
|:---|:---|
|[ScrollDown()](./expressxr.ui.autoscrollrect.scrolldown.md)|Starts scrolling up.|
|[ScrollToBottom(bool)](./expressxr.ui.autoscrollrect.scrolltobottom.md)|Scrolls to the bottom instantly.|
|[ScrollToTop(bool)](./expressxr.ui.autoscrollrect.scrolltotop.md)|Scrolls to the top instantly.|
|[ScrollUp()](./expressxr.ui.autoscrollrect.scrollup.md)|Starts scrolling up.|

## Properties

|Name|Description|
|:---|:---|
|[AutoScrolling](./expressxr.ui.autoscrollrect.autoscrolling.md)|If enabled, the rect will scroll automatically.|

