# Data Gatherer

*class in ExPresSXR.Experimentation.DataGathering / Extends MonoBehavior*  
*GameObject instantiable via GameObject/Data Gatherer*

## Description

The Data Gatherer is a component to extract and save data in a Unity Scene.
All values that are specified in the Data Gatherer will be stored in a CSV-formatted file which will be saved at the path and/or be send via http POST to a server.


Adding new columns to be exported is handled via Drag&Drop similar to Unity's Event System:
When **+**-Button in the editor for the `dataBindings`-array a new entry is generated where a column name and a GameObject can be specified.
Once a GameObject is given a public non-void method or public member can be be set. This value will be read /method will be called every time a new CSV-line is exported.

Please note that only primitive, positional values (Position, Rotation) and Strings can be exported here.
Should other values be exported a function converting a value into a string can be created for that purpose.
This also applies for value from static fields that do not have a GameObject associated with them (e.g. `Application.version`).

```C#
class ExportWrapperClass
{
    public static string getApplicationVersion() => Application.version;

    // Assuming myObject is defined and has a function "getExportValue()"
    public static string getMyObjectExportValue() => myObject.getExportValue();
}
```

[InputActions](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.InputAction.html) to be exported can be selected via the separate InputActionBinding-Property by selecting them via by pressing the ObjectPicker(Circle with a dot).
Usually there two are separate values for an action (e.g. `Select` and `Select Value`). The non-value action will return a simple Boolean (true/false) if that action is performed while the second one will return a value (e.g. the grip strength).
All InputActions can be inspected at `Assets/External/Samples/XR Interaction Toolkit/2.0.1/Starter Assets/XRI Default Input Actions.inputactions`TODO: UPDATE LOCATION

Some special values of the `TutorialButtonQuiz` return multiple values. Selecting these values will automatically add all the correct column names.

If `includeTimestamp` is checked an UNIX timestamp will be added as first column of the CSV.

The export can either be performed periodically and/or when an InputAction is performed.
The InputActions can added to the InputActionTrigger-Array similar to the InputActions to export but one with `ActionType.Button` must be selected.
Periodic exports will be performed when enabled and the export time is greater than zero.

To test the print or export(only at runtime) values the corresponding button in the editor can be pressed.

*Please Note: Currently new DataGatheringBindings will not be added with initial values. Also if the inspector is loaded no values in the list can be removed until one was added.*

## Members

### Public Properties

- `string dataExportType`: Wether the data should be exported to disk, via http or both.
- `string localExportPath`: If exporting to disk the path where the file is stored. If the file dis oes not end with one of the following file extensions `.txt`, `.log` or `.csv`, they `.csv` wil be added per default. The values will usually be stored in a subfolder of the AppData-Folder to ensure writing privilege. To open it hit Window-Key + R, then enter %APPDATA%.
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
