# Picture Data

*serializable class in ExPresSXR.Presentation.Pictures*  
*(Data) Asset creatable via added via Asset Creation Menu*

## Description

Holds the data (pictures, tiles, description) used by a [Picture Scroll Viewer](/Presentation/Pictures/PictureScrollViewer.md).

## Members

### Public Properties

- `string Title`: The title of the picture collection.
- `string Description`: The description of the picture collection. Shown as Info Text.
- `Sprite[] Pictures`: List of viewable images in the picture collection, ordered from first to last.
- `int NumPictures`: *(Readonly)+ Number of pictures in this asset.
