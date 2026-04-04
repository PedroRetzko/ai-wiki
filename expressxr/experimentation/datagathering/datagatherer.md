# DataGatherer

Class in [ExPresSXR.Experimentation.DataGathering](./expressxr.experimentation.datagathering.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


The Data Gatherer is a component to extract and save data in a Unity Scene.
All values that are specified in the Data Gatherer will be stored in a CSV-formatted file which will be saved at the path and/or be send via http POST to a server.

A more detailed description of the capabilities of the `Data Gatherer` can be found in the [DataGathering-Tutorial](Data-Gathering) which is also available in the editor under "ExPresS XR &gt; Data Gathering".

Some important things to note:  

- The DataGatherer can automatically export values but any script can export new values at any time calling`ExportNewCsvLine()`.
- When played in the editor the Values will be stored at `Application.dataPath`. The Build will store it at the apps data-path (e.g. `%APPDATA%` on Windows)
- While `includeTimestamp` is optional it is recommended to include it as the export times might differ by a few milliseconds.
- The shortest somewhat stable value for `periodicExportTime` was about `0.01s`. 
- Using `exportDuringUpdate` the exports were around 0.02 on a Valve Index (aprox. `Time.DeltaTime` with 60FPs).


```csharp
public class DataGatherer : MonoBehaviour
```

## Enums

|Name|Description|
|:---|:---|
|[ExportType](./expressxr.experimentation.datagathering.datagatherer.exporttype.md)|How data is exported.|
|[SeparatorType](./expressxr.experimentation.datagathering.datagatherer.separatortype.md)|Type of separating csv columns.|

## Fields

|Name|Description|
|:---|:---|
|[DEFAULT_EXPORT_FILE_ENDING](./expressxr.experimentation.datagathering.datagatherer.default_export_file_ending.md)|Default file ending used if a path does not provide a file extension considered valid.|
|[DEFAULT_EXPORT_FILE_NAME](./expressxr.experimentation.datagathering.datagatherer.default_export_file_name.md)|Default path to the export file created to safe the data.|
|[DELTA_TIME_COLUMN_NAME](./expressxr.experimentation.datagathering.datagatherer.delta_time_column_name.md)|Name of the automatically generated delta time (duration of current frame) column.|
|[EXPORT_FILE_ENDINGS](./expressxr.experimentation.datagathering.datagatherer.export_file_endings.md)|File endings considered valid log file paths. If the files do not match one of these endings, s|
|[HUMAN_READABLE_TIME_COLUMN_NAME](./expressxr.experimentation.datagathering.datagatherer.human_readable_time_column_name.md)|Name of the automatically generated timestamp (number) column.|
|[timestampPretty](./expressxr.experimentation.datagathering.datagatherer.timestamppretty.md)|Format for a pretty timestamp with a space separating date and time.|
|[timestampSafe](./expressxr.experimentation.datagathering.datagatherer.timestampsafe.md)|Format for a safe timestamp with a underscore separating date and time.|
|[UNITY_TIME_COLUMN_NAME](./expressxr.experimentation.datagathering.datagatherer.unity_time_column_name.md)|Name of the automatically generated unitx time (seconds since app start) column.|
|[UNIX_TIME_COLUMN_NAME](./expressxr.experimentation.datagathering.datagatherer.unix_time_column_name.md)|Name of the automatically generated unix timestamp (date + time in UTC) column.|

## Methods

|Name|Description|
|:---|:---|
|[AddNewBinding(DataGatheringBinding)](./expressxr.experimentation.datagathering.datagatherer.addnewbinding.md)|Adds a DataGatheringBinding to the end of the exported Data Bindings. Use this function carefully as this rather expensive and it will not add a new column the header, if the file is already open.|
|[ExportNewCSVLine()](./expressxr.experimentation.datagathering.datagatherer.exportnewcsvline.md)|Exports a new line with the current values.|
|[GetExportCSVHeader()](./expressxr.experimentation.datagathering.datagatherer.getexportcsvheader.md)|Calculates the CSV header for the current configuration and bindings.|
|[GetExportCSVLine()](./expressxr.experimentation.datagathering.datagatherer.getexportcsvline.md)|Reads the current values, exporting them as CSV string.|
|[GetLocalSavePath()](./expressxr.experimentation.datagathering.datagatherer.getlocalsavepath.md)|Returns the local safe path either in appdata or in the editor.|
|[ValidateBindings(bool)](./expressxr.experimentation.datagathering.datagatherer.validatebindings.md)|Utility function called by the editor internally to validate the bindings.|

## Properties

|Name|Description|
|:---|:---|
|[ColumnSeparator](./expressxr.experimentation.datagathering.datagatherer.columnseparator.md)|Actual separator character used for the columns. Defined by the Separator if not set to 'Custom'.|
|[DataBindings](./expressxr.experimentation.datagathering.datagatherer.databindings.md)|Values and function return values to be exported.|
|[DataExportType](./expressxr.experimentation.datagathering.datagatherer.dataexporttype.md)|How the export should be performed. Either saving to a file or posting as http request.|
|[EscapeColumns](./expressxr.experimentation.datagathering.datagatherer.escapecolumns.md)|If all columns should be escaped to prevent format issues.|
|[ExportDuringUpdateEnabled](./expressxr.experimentation.datagathering.datagatherer.exportduringupdateenabled.md)|Will automatically export data each frame in the Update() function.|
|[HttpExportPath](./expressxr.experimentation.datagathering.datagatherer.httpexportpath.md)|Url to post data to when exports should be performed via http.|
|[IncludeDeltaTime](./expressxr.experimentation.datagathering.datagatherer.includedeltatime.md)|Includes the unity delta time.|
|[IncludeHumanReadableTimestamp](./expressxr.experimentation.datagathering.datagatherer.includehumanreadabletimestamp.md)|Includes a timestamp in a human-readable format ('yyyy-MM-dd HH:mm:ss'). Its value is relative to the computers local timezone.|
|[IncludeUnityTime](./expressxr.experimentation.datagathering.datagatherer.includeunitytime.md)|Includes the unity time (time since the app was started).|
|[IncludeUnixTimestamp](./expressxr.experimentation.datagathering.datagatherer.includeunixtimestamp.md)|Includes a unix (numeric) timestamp.|
|[InputActionDataBindings](./expressxr.experimentation.datagathering.datagatherer.inputactiondatabindings.md)|InputAction values values to be exported.|
|[InputActionTrigger](./expressxr.experimentation.datagathering.datagatherer.inputactiontrigger.md)|Input actions that trigger an export when performed.|
|[LocalExportPath](./expressxr.experimentation.datagathering.datagatherer.localexportpath.md)|Path to the local export directory relative to the apps data directory (Application.persistentDataPath).|
|[NewExportFilePerPlaythrough](./expressxr.experimentation.datagathering.datagatherer.newexportfileperplaythrough.md)|When enabled a timestamped export file is created each time the app is started.|
|[PeriodicExportEnabled](./expressxr.experimentation.datagathering.datagatherer.periodicexportenabled.md)|When enabled, updates are performed periodically after `_periodicExportTime` seconds.|
|[PeriodicExportTime](./expressxr.experimentation.datagathering.datagatherer.periodicexporttime.md)|Frequency in seconds after which an automatic export is triggered, when enabled.|
|[Separator](./expressxr.experimentation.datagathering.datagatherer.separator.md)|Separator type used for the columns.|

