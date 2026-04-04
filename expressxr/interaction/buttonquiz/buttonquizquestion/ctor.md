# ButtonQuizQuestion(int,VideoClip,string,GameObject,string,GameObject[],string[],bool[],VideoClip,string,GameObject,string)

Constructor in [ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md)

## Summary


Contructor for a ButtonQuizQuestion.


```csharp
public ButtonQuizQuestion(int itemIdx, VideoClip questionVideo, string questionVideoUrl, GameObject questionObject, string questionText, GameObject[] answerObjects, string[] answerTexts, bool[] correctAnswers, VideoClip feedbackVideo, string feedbackVideoUrl, GameObject feedbackObject, string feedbackText)
```

## Parameters

|Name|Description|
|:---|:---|
|`int` itemIdx|Id of the question.|
|`UnityEngine.Video.VideoClip` questionVideo|Question video shown.|
|`string` questionVideoUrl|Question video URL shown (ignored if `questionVideo` is provided).|
|`UnityEngine.GameObject` questionObject|Question displayed|
|`string` questionText|Question text displayed.|
|`UnityEngine.GameObject[]` answerObjects|Answer objects displayed.|
|`string[]` answerTexts|Answer texts displayed.|
|`bool[]` correctAnswers|Correct answers.|
|`UnityEngine.Video.VideoClip` feedbackVideo|Feedback video shown.|
|`string` feedbackVideoUrl|Feedback video URL shown (ignored if `feedbackVideo` is provided).|
|`UnityEngine.GameObject` feedbackObject|Feedback object shown.|
|`string` feedbackText|Feedback text shown.|

