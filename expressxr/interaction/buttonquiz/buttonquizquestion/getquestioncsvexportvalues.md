# ButtonQuizQuestion.GetQuestionCsvExportValues(char)

Method in [ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md)

## Summary


Returns the csv header of the question as csv-string.


```csharp
public string GetQuestionCsvExportValues(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

A multi-line csv string of the export data of all questions.

