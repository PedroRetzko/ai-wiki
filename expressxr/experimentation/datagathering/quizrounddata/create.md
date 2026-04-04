# QuizRoundData.Create(ButtonQuizQuestion,QuizButton[],McConfirmButton,ButtonQuizConfig,int[],int,string,GameObject[],VideoClip,string)

Method in [QuizRoundData](./expressxr.experimentation.datagathering.quizrounddata.md)

## Summary


Creates a new QuizRoundData object for the current quiz round, calculating all necessary data.


```csharp
public static QuizRoundData Create(ButtonQuizQuestion question, QuizButton[] buttons, McConfirmButton mcConfirmButton, ButtonQuizConfig config, int[] answerPermutation, int askOrderIdx, string feedbackText, GameObject[] feedbackObjects, VideoClip feedbackVideo, string feedbackVideoUrl)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Interaction.ButtonQuiz.ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md) question|Question object for the round.|
|[ExPresSXR.Interaction.ButtonQuiz.QuizButton\[\]](./expressxr.interaction.buttonquiz.quizbutton.md) buttons|Buttons for the round.|
|[ExPresSXR.Interaction.ButtonQuiz.McConfirmButton](./expressxr.interaction.buttonquiz.mcconfirmbutton.md) mcConfirmButton|Multiple Choice Buttons for the round.|
|[ExPresSXR.Interaction.ButtonQuiz.ButtonQuizConfig](./expressxr.interaction.buttonquiz.buttonquizconfig.md) config|Quiz Config of the quiz.|
|`int[]` answerPermutation|Answer Permutation for this round.|
|`int` askOrderIdx|The index of the current question relative to the question permutation.|
|`string` feedbackText|Feedback text shown this round.|
|`UnityEngine.GameObject[]` feedbackObjects|Feedback text shown this round.|
|`UnityEngine.Video.VideoClip` feedbackVideo|Feedback video shown this round.|
|`string` feedbackVideoUrl|Feedback video url shown this round.|

## Returns

A new QuizRoundData generated from the data.

