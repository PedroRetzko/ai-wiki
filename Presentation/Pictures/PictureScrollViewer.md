# Picture Scroll Viewer

*class in ExPresSXR.Presentation.Pictures / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

This component allows automatically scrolling through a set of pictures automatically whilst presenting additional information like a title and description.  
The scrolling can either be done via a [Slider](/Presentation/Pictures/ValueRangeInteractable.md) or automatically via code or buttons.
The class [PictureData](/Presentation/Pictures/PictureData.md) along with the component [Picture Data Provider](/Presentation/Pictures/PictureDataProvider.md) allow associating data with a interactable, which can be put in a socket. Once receiving a picture data it gets automatically added or removed. 

The scrolling can be one of three behaviors: Either with a constant speed or time or snap to each picture individually.

The spacing and cropping of the pictures is done via a scroll rect component, which contains a "Horizontal Layout Group"-Container. New image-GameObjects containing the pictures get added and removed automatically once data has been added to simplify your workflow. The height of the content container (minus vertical padding)determines the height of the image, while the width of the image in relation to the height determines it's width to preserve it's aspect ratio.

Use the "Scroll Viewer Table"- and "Polaroids Table"-prefabs as an example of how to configure and control it in VR. If you want to create new PictureData-Interactables make sure they are tagged with `PictureData` (or use another tag for the socket) and create a new asset via the right-click menu in the Project Explorer under "Create > ExPresS XR > Picture Data".


## Members

### Editor Properties

- `float _scrollValue`: *READONLY IN INSPECTOR* reflects the current raw scroll value. Reflects a value between 0.0f and 1.0f.
- `string _noPicturesTitle`: Text if no picture data is displayed. Default: `"Insert Pictures to Inspect"`
- `ScrollRect _scrollRect`: ScrollRect for scrolling though the pictures.
- `RectTransform _picturesContainer`: Container holding the pictures. Should be a child of the scrollRect.
- `Slider _slider`: Slider for manually scrolling through the picture data.
- `TMP_Text _titleText`: Component for displaying the title set in the PictureData.
- `TMP_Text _infoTextDisplay`: Component for displaying the info text set in the PictureData.
- `XRSocketInteractor _pictureDataSocket`: Optional Socket accepting and automatically updating the current PictureData.

### Public Properties

- `PictureData PictureData`: Current picture data currently displayed.
- `ScrollType _scrollBehavior`: Mode how (automatic) scrolls behave. Both ConstantDuration and ConstantSpeed scroll smooth while PictureSnap snaps to each picture.
- `float AutoScrollDuration`: Duration in seconds it takes when (auto) scrolling from side to side. _scrollType must be set to ScrollType.ConstantDuration. Default: `10.0f`
- `float AutoScrollSpeed`: Speed in pixel per seconds when (auto) scrolling from side to side. _scrollType must be set to ScrollType.ConstantSpeed. Default: `20.0f`
- `float PictureSnapDuration`: Duration in seconds a single picture is shown when (auto) scrolling from left to right. _scrollType must be set to ScrollType.PictureSnap. Default: `3.0f`
- `bool AutoScrollRight`: If true, enabled will automatically scroll right. If AutoScrollLeft is also enabled, scrolling will be stopped.
- `bool AutoScrollLeft`: If true, enabled will automatically scroll left. If AutoScrollRight is also enabled, scrolling will be stopped.
- `bool HasPictureData`: *(Readonly)* If the a PictureData is set.
- `int NumPictures`: *(Readonly)* Number of pictures of the current PictureData or zero if it is null.
- `Sprite[] Pictures`: *(Readonly)* Pictures of the current PictureData or an empty array if it is null.
- `float ContentWidth`: *(Readonly)* Width in pixels of the _picturesContainer or zero if it is null.


### Public Methods

- `void ScrollManualLeft()`: Scrolls a bit to the left.
- `void ScrollManualRight()`: Scrolls a bit to the right.
- `void AddDeltaScrollRectOffset(float offset)`: Adds the given delta offset to the scroll.
- `void ChangeScrollValue(float value, bool controlSlider = true)`: Sets the current scroll value and optionally controlling the slider too.

### Events

- `OnPictureDataChanged`: Emitted each time the value for pictureData changes (added/removed).
- `OnPictureDataAdded`: Emitted each time the pictureData is changed to a non-null value.
- `OnPictureDataRemoved`: Emitted each time the pictureData is changed to a null value.
- `OnAutoScrollActive<bool, bool>`: Emitted once autoscroll in either direction was or is activated. Parameters are for autoscroll left and right respectively.
- `OnAutoScrollInactive`: Emitted when both left and right autoscroll gets deactivated.
- `OnPicturesStartReached`: Emitted once at the leftmost point (start) of the picture sequence has been reached.
- `OnPicturesMidReached`: Emitted when the scroll value is moved but it is not at the left- nor the rightmost point.
- `OnPicturesEndReached`: Emitted once at the rightmost point (end) of the picture sequence has been reached.


## Enums

- `ScrollType`: Defines how the Picture Scroll Viewer scrolls. Either with a `ConstantDuration`, `ConstantSpeed` in pixels per seconds or snapping to each picture for a certain time with `PictureSnap`.