# ButtonQuizQuestion.GetEmptyCsvExportValues(char)

Method in [ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md)

## Summary


Returns an empty CSV string matching the column count of NUM_CSV_EXPORT_COLUMNS.


```csharp
public static string GetEmptyCsvExportValues(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

A string containing NUM_CSV_EXPORT_COLUMNS empty csv-columns.

