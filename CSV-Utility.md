# CSV Utility

*class in ExPresSXR.Experimentation.DataGathering / Extends MonoBehavior*  

## Description

Utility functions any values for CSV serialization, internally used by the DataGatherer.

## Members

### Public Static Methods

- `string JoinAsCsv<T>(T[] values, char sep = DEFAULT_COLUMN_SEPARATOR, bool filterEmpty = false)`: Joins the values into a CSV line using the given separator and filtering empty values if desired.
- `string ArrayToString<T>(T[] values, char sep = DEFAULT_ARRAY_SEPARATOR)`: Joins the values into a string representing an array using the given separator.
- `string EmptyCSVColumns(int numCols, char sepChar = DEFAULT_COLUMN_SEPARATOR)`: Returns an CSV having 'num' empty columns using 'sepChar' as separator, i.e. 'num'-1 contains 'sepChar's.
- `public string GetVideoName(VideoClip video, string streamedVideo = "")`: Returns the name of a video with an optional support for videos-paths from the StreamingAssets-Folder. Video clips override the streamed path. In case video is null the full path of 'streamedVideo' is returned or and empty string if omitted.

### Constants

- `char DEFAULT_COLUMN_SEPARATOR = ';'`: The character that is used as default for separating csv columns. The default is not ',' as it interferes with string representations of vectors and floats.
- `DEFAULT_COLUMN_SEPARATOR_STRING = ";"`: Same as DEFAULT_COLUMN_SEPARATOR but as string so it can be used with static strings.
- `DEFAULT_ARRAY_SEPARATOR = ','`: The character that is used to separate values in an array. The default is not ',' as it interferes with string representations of vectors and floats.