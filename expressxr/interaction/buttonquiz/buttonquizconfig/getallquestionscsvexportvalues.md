# ButtonQuizConfig.GetAllQuestionsCsvExportValues(char)

Method in [ButtonQuizConfig](./expressxr.interaction.buttonquiz.buttonquizconfig.md)

## Summary


Returns a CSV-formatted string of all export values all QuizQuestions with header: `QuizQuestion.GetQuestionCsvHeader()`.


```csharp
public string GetAllQuestionsCsvExportValues(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR)
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

A multi-line csv string of the export data of all questions.

