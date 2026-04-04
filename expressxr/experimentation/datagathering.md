# ExPresSXR.Experimentation.DataGathering Namespace

## Summary

Classes for gathering data.


## Attributes

|Name|Description|
|:---|:---|
|[HeaderReplacementAttribute](./expressxr.experimentation.datagathering.headerreplacementattribute.md)|Helper attribute for header replacements with multi Columns. The header-fields can be provided as individual parameters for the annotation.|
|[HeaderReplacementNoticeAttribute](./expressxr.experimentation.datagathering.headerreplacementnoticeattribute.md)|Helper attribute for header replacement notifications with multi Columns.|
|[MultiColumnValueAttribute](./expressxr.experimentation.datagathering.multicolumnvalueattribute.md)|Helper attribute to annotate multi Columns.|

## Classes

|Name|Description|
|:---|:---|
|[AttributeHelpers](./expressxr.experimentation.datagathering.attributehelpers.md)|A class containing various helpers for using custom attributes.|
|[CsvUtility](./expressxr.experimentation.datagathering.csvutility.md)|Utility functions any values for CSV serialization, internally used by the DataGatherer.|
|[DataGatherer](./expressxr.experimentation.datagathering.datagatherer.md)|The Data Gatherer is a component to extract and save data in a Unity Scene. All values that are specified in the Data Gatherer will be stored in a CSV-formatted file which will be saved at the path and/or be send via http POST to a server.  A more detailed description of the capabilities of the `Data Gatherer` can be found in the [DataGathering-Tutorial](Data-Gathering) which is also available in the editor under "ExPresS XR &gt; Data Gathering".  Some important things to note:    - The DataGatherer can automatically export values but any script can export new values at any time calling`ExportNewCsvLine()`. - When played in the editor the Values will be stored at `Application.dataPath`. The Build will store it at the apps data-path (e.g. `%APPDATA%` on Windows) - While `includeTimestamp` is optional it is recommended to include it as the export times might differ by a few milliseconds. - The shortest somewhat stable value for `periodicExportTime` was about `0.01s`.  - Using `exportDuringUpdate` the exports were around 0.02 on a Valve Index (aprox. `Time.DeltaTime` with 60FPs).|
|[DataGatheringBinding](./expressxr.experimentation.datagathering.datagatheringbinding.md)|A class to represent a binding of a value from some GameObject's Component to be used by DataGatherer.  The values can be either return values of public functions or public members. Using reflections these values will automatically be read when data is required to be exported.|
|[DataGatheringHelpers](./expressxr.experimentation.datagathering.datagatheringhelpers.md)|Utility functions for data gathering.|
|[QuizRoundData](./expressxr.experimentation.datagathering.quizrounddata.md)|A data wrapper for exporting relevant data when answering the relevant data after answering a button quiz question.|

