# QuizUtility.GetAnswerPermutation(ButtonQuizConfig,ButtonQuizQuestion)

Method in [QuizUtility](./expressxr.interaction.buttonquiz.quizutility.md)

## Summary


Get a permutation of the valid answers of a question.
Indices of unused answer indices will be set to -1.


```csharp
public static int[] GetAnswerPermutation(ButtonQuizConfig config, ButtonQuizQuestion question)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Interaction.ButtonQuiz.ButtonQuizConfig](./expressxr.interaction.buttonquiz.buttonquizconfig.md) config|Configuration of the Quiz.|
|[ExPresSXR.Interaction.ButtonQuiz.ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md) question|Question for which a answer permutation should be created.|

## Returns

A Permutation of the answers indices.

