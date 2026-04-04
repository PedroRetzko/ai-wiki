# ButtonQuizConfig.GetConfigCsvHeader(char)

Method in [ButtonQuizConfig](./expressxr.interaction.buttonquiz.buttonquizconfig.md)

## Summary


Returns the csv header of the config.
The header is: "quizMode,questionOrdering,answersAmount,answersOrdering,questionType,answerType,feedbackMode,feedbackType"


```csharp
public static string GetConfigCsvHeader(char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`char` sep|Separator character (Default: DataGatherer.DEFAULT_COLUMN_SEPARATOR).|

## Returns

The configs csv header string.

