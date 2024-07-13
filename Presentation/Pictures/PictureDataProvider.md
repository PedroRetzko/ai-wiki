# Picture Data

*class in ExPresSXR.Presentation.Pictures / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Interface component to access and associate a [Picture Data](/Presentation/Pictures/PictureData.md) with a GameObject to be accessed by a [Picture Scroll Viewer](/Presentation/Pictures/PictureScrollViewer.md) automatically.  
Also provides an interface to localize and alter the text fields of the picture data.

## Members

### Public Properties

- `PictureData data`: Picture data to be provided.

### Public Methods

- `void SetDataTitle(string title)`: Allows to set the PictureData's title to be localized.
- `void SetDataDescription(string description)`: Allows to set the PictureData's description to be localized.