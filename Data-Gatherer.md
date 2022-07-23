# Data Gatherer

*class in ExPresSXR.Experimentation.DataGathering / Extends MonoBehavior*  
*GameObject instantiable via GameObject/Data Gatherer*

## Description

The Data Gatherer is a component to extract and save data in a Unity Scene.
All values that are specified in the Data Gatherer will be stored in a CSV-formatted file which will be saved at the path and/or be send via http POST to a server.

A more detailed description of the capabilities of the `Data Gatherer` can be found [Data Gathering Tutorial](TODO:REF:DataGathering) which is also available in the editor under "ExPress XR > Data Gathering".

*Please Note: Currently new DataGatheringBindings will not be added with initial values. Also if the inspector is loaded no values in the list can be removed until one was added.*

## Members

### Public Properties

- `string dataExportType`: Whether the data should be exported to disk, via http or both.
- `string localExportPath`: If exporting to disk the path where the file is stored. If the file does not end with one of the following file extensions `.txt`, `.log` or `.csv`, they `.csv` wil be added per default. The values will usually be stored in a subfolder of the AppData-Folder to ensure writing privilege. To open it hit Window-Key + R, then enter %APPDATA%.
- `string httpExportPath`: The URI a HTTP-post is sent to (requires a server listening to POSTs on that URI).
- `InputActionReference[] inputActionTrigger`: An Array of InputAction of **ActionType = Button** that trigger an export.
- `bool periodicExportEnabled`: If enabled, exports a CSV line every `periodicExportTime` seconds.
- `float periodicExportTime`: Duration in between periodic exports in seconds, only if `periodicExportTimeEnabled` is set
- `bool includeTimeStamp`: If enabled, adds an UNIX timestamp as first column to the CSV with column_name `time`.
- `DataGatheringBinding[] dataBindings`: The DataGatheringBindings that are specify which values of GameObjects are exported.
- `InputActionReference[] inputActionDataBindings`: All InputActions that who's values are polled and exported. The name of the InputAction is used as column name.

### Public Methods

- `void ExportNewCSVLine()`: When called starts exporting a new csv line if possible.
- `string GetExportCSVLine()`: Returns a CSV line with all specified values.
- `string GetExportCSVHeader()`: Returns the CSV header for all specified values.
- `void ValidateBindings()`: Validates all bindings and prints a warnings for all invalid DataGatheringBindings.
- `public string GetLocalSavePath()`: Returns the absolute (full) path to the file where the CSV should be saved.

### Enums

`DataExportType`: Used to specify how the CSV should be exported.
