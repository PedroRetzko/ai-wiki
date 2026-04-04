# ButtonQuiz.GetCurrentQuestionIdx()

Method in [ButtonQuiz](./expressxr.interaction.buttonquiz.buttonquiz.md)

## Summary


Gets the index of the current question (not the latest answered) specified in the config (i.e. `QuizQuestion.itemIdx`).
Is only same as `GetCurrentQuestionNumber()` if questions are **not** shuffled.


```csharp
public int GetCurrentQuestionIdx();
```

