# QuizRoundData.GetEmptyCsvExportValues(char)

Method in [QuizRoundData](./expressxr.experimentation.datagathering.quizrounddata.md)

## Summary


Provides a string of empty columns for the quiz data. Used to maintain no mess up the format when exporting but no QuizRoundData was created.  Contains `NUM_CSV_EXPORT_COLUMNS` columns.


```csharp
public static string GetEmptyCsvExportValues(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

Empty of the provided headers.

