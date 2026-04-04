# ButtonQuiz.GetConfigCsvExportValues(char)

Method in [ButtonQuiz](./expressxr.interaction.buttonquiz.buttonquiz.md)

## Summary


Returns the export values config currently used. If none was set, empty columns will be returned.


```csharp
public string GetConfigCsvExportValues(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

A csv-string containing all important values of the quiz config.

