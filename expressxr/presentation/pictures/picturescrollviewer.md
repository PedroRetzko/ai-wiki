# PictureScrollViewer

Class in [ExPresSXR.Presentation.Pictures](./expressxr.presentation.pictures.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows scrolling through a set of pictures interactively.


```csharp
public class PictureScrollViewer : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnAutoScrollActive](./expressxr.presentation.pictures.picturescrollviewer.onautoscrollactive.md)|Emitted when auto scrolling was activated, providing the values for scrolling left and right respectively.|
|[OnAutoScrollInactive](./expressxr.presentation.pictures.picturescrollviewer.onautoscrollinactive.md)|Emitted when auto scrolling was deactivated.|
|[OnPictureDataAdded](./expressxr.presentation.pictures.picturescrollviewer.onpicturedataadded.md)|Emitted when the picture data was changed to a not-null value.|
|[OnPictureDataChanged](./expressxr.presentation.pictures.picturescrollviewer.onpicturedatachanged.md)|Emitted when the picture data changes.|
|[OnPictureDataRemoved](./expressxr.presentation.pictures.picturescrollviewer.onpicturedataremoved.md)|Emitted when the picture data was changed to null.|
|[OnPicturesEndReached](./expressxr.presentation.pictures.picturescrollviewer.onpicturesendreached.md)|Emitted when the scrolling reached the end.|
|[OnPicturesMidReached](./expressxr.presentation.pictures.picturescrollviewer.onpicturesmidreached.md)|Emitted when scrolling to a midpoint (not start or end).|
|[OnPictureSnapped](./expressxr.presentation.pictures.picturescrollviewer.onpicturesnapped.md)|Emitted when snapping to a picture. Requires `ScrollType` set to `PictureSnap`.|
|[OnPicturesStartReached](./expressxr.presentation.pictures.picturescrollviewer.onpicturesstartreached.md)|Emitted when the scrolling reached the start.|

## Methods

|Name|Description|
|:---|:---|
|[AddDeltaScrollRectOffset(float)](./expressxr.presentation.pictures.picturescrollviewer.adddeltascrollrectoffset.md)|Adds the given delta offset to the scroll.|
|[ChangeScrollValue(float,bool)](./expressxr.presentation.pictures.picturescrollviewer.changescrollvalue.md)|Sets the current scroll value and optionally controlling the slider too.|
|[InternalUpdatePictureData()](./expressxr.presentation.pictures.picturescrollviewer.internalupdatepicturedata.md)|Internally use to update the picture data in the editor.|
|[ScrollManualLeft()](./expressxr.presentation.pictures.picturescrollviewer.scrollmanualleft.md)|Scrolls a bit to the left.|
|[ScrollManualRight()](./expressxr.presentation.pictures.picturescrollviewer.scrollmanualright.md)|Scrolls a bit to the right.|

## Properties

|Name|Description|
|:---|:---|
|[AutoScrollDuration](./expressxr.presentation.pictures.picturescrollviewer.autoscrollduration.md)|Duration in seconds it takes when (auto) scrolling from side to side. _scrollType must be set to ScrollType.ConstantDuration.|
|[AutoScrollLeft](./expressxr.presentation.pictures.picturescrollviewer.autoscrollleft.md)|If true, enabled will automatically scroll left. If AutoScrollRight is also enabled, scrolling will be stopped.|
|[AutoScrollRight](./expressxr.presentation.pictures.picturescrollviewer.autoscrollright.md)|If true, enabled will automatically scroll right. If AutoScrollLeft is also enabled, scrolling will be stopped.|
|[AutoScrollSpeed](./expressxr.presentation.pictures.picturescrollviewer.autoscrollspeed.md)|Speed in pixel per seconds when (auto) scrolling from side to side. _scrollType must be set to ScrollType.ConstantSpeed.|
|[ContentWidth](./expressxr.presentation.pictures.picturescrollviewer.contentwidth.md)|Calculated width of the displayed images. Zero if no picture data exists.|
|[HasPictureData](./expressxr.presentation.pictures.picturescrollviewer.haspicturedata.md)|The viewer hold any picture data.|
|[NumPictures](./expressxr.presentation.pictures.picturescrollviewer.numpictures.md)|Number of pictures in the current picture data. Zero if no picture data exists.|
|[PictureData](./expressxr.presentation.pictures.picturescrollviewer.picturedata.md)|Current picture data currently displayed.|
|[Pictures](./expressxr.presentation.pictures.picturescrollviewer.pictures.md)|A list of the sprites displaying the pictures. An empty array if no picture data exists.|
|[PictureSnapDuration](./expressxr.presentation.pictures.picturescrollviewer.picturesnapduration.md)|Duration in seconds a single picture is shown when (auto) scrolling from left to right. _scrollType must be set to ScrollType.PictureSnap.|
|[ScrollBehavior](./expressxr.presentation.pictures.picturescrollviewer.scrollbehavior.md)|Mode how (automatic) scrolls behave. Both ConstantDuration and ConstantSpeed scroll smooth while PictureSnap snaps to each picture.|

