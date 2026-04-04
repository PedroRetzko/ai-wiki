# QuizUtility

Class in [ExPresSXR.Interaction.ButtonQuiz](./expressxr.interaction.buttonquiz.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Helper class for the button quiz.


```csharp
public class QuizUtility : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[AllEntriesTrue(bool[])](./expressxr.interaction.buttonquiz.quizutility.allentriestrue.md)|Checks if all values are true.|
|[ArrayMatch(bool[],bool[])](./expressxr.interaction.buttonquiz.quizutility.arraymatch.md)|Checks if bth arrays are equal regarding their elements.  Can be used to check if a question was answered completely right or wrong.|
|[ExtractButtonPressStates(QuizButton[])](./expressxr.interaction.buttonquiz.quizutility.extractbuttonpressstates.md)|Converts an array of QuizButtons to a bool array representing their pressed states. Null-Buttons are considered not pressed.|
|[FirstIndexTrue(bool[])](./expressxr.interaction.buttonquiz.quizutility.firstindextrue.md)|Extracts the first index where an entry is true. Returns -1 if none is true.|
|[GameObjectArrayToNameString(GameObject[],char)](./expressxr.interaction.buttonquiz.quizutility.gameobjectarraytonamestring.md)|Converts a GameObject to a array representation using the GameObjects name or an empty string.|
|[GenerateIdentityArray(int)](./expressxr.interaction.buttonquiz.quizutility.generateidentityarray.md)|Generates an array with size equal `length` where every element holds its index, i.e. [0, 1, 2, ..., length]|
|[GetAnswerPermutation(ButtonQuizConfig,ButtonQuizQuestion)](./expressxr.interaction.buttonquiz.quizutility.getanswerpermutation.md)|Get a permutation of the valid answers of a question. Indices of unused answer indices will be set to -1.|
|[GetNumAnswersForQuestion(ButtonQuizConfig,ButtonQuizQuestion)](./expressxr.interaction.buttonquiz.quizutility.getnumanswersforquestion.md)|eturns the number of answers for a question.|
|[MakeStreamingAssetsVideoPath(string)](./expressxr.interaction.buttonquiz.quizutility.makestreamingassetsvideopath.md)|Converts a relative path to a StreamingAssets-Path whilst ensuring the path refers to an `.mp4` or `.mov` video file.|
|[PermuteArray<T>(T[],int[])](./expressxr.interaction.buttonquiz.quizutility.permutearray.md)|Permutes an array using the given permutation as indices. Both arrays must be of same length. Entries in the permutation array less 0 will be ignored and no entries will be added.|
|[SelectedButtonMaxTriggerTime(QuizButton[])](./expressxr.interaction.buttonquiz.quizutility.selectedbuttonmaxtriggertime.md)|Returns the maximum trigger time of *pressed* QuizButtons. If none is pressed or the array is empty returns -1.0f.|
|[Shuffle(int[])](./expressxr.interaction.buttonquiz.quizutility.shuffle.md)|Returns a shuffled copy of the given array. Uses a Fisher-Yates-Shuffle.|

