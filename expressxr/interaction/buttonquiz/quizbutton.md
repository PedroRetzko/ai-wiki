# QuizButton

Class in [ExPresSXR.Interaction.ButtonQuiz](./expressxr.interaction.buttonquiz.md)

Inherits from [`Button`](./expressxr.interaction.valuerangeinteractable.button.md)

## Summary


An expansion of `BaseButton` representing the Button that is used when answering a `TutorialButtonQuiz`.

It is able to display answer options in the form of text and GameObject that will hover above the press anchor.
In order to display the GameObjects it is advised to create a Prefab.
Also move them a bit up on the y-axis and if they should be made interactable add a `XRGrabInteractable` to it.

Most logic is restricted to non-Toggle-Mode as Toggle-Mode is used when the quiz is in MultipleChoice-Mode. If in MultipleChoice-Mode the button will be automatically set to Toggle-Mode and the feedback is handled via an extra (See `McConfirmButton`).

When pressed the events `OnPressedCorrect` and `OnPressedIncorrect` are invoked to notify if the button was pressed correctly or not.


```csharp
public class QuizButton : Button
```

## Fields

|Name|Description|
|:---|:---|
|[OnAnsweredCorrect](./expressxr.interaction.buttonquiz.quizbutton.onansweredcorrect.md)|Invoked via `NotifyChoice()` when the button was pressed (in non-ToggleMode) and the answer was correct.|
|[OnAnsweredIncorrect](./expressxr.interaction.buttonquiz.quizbutton.onansweredincorrect.md)|Invoked via `NotifyChoice()` when the button was pressed (in non-ToggleMode) and the answer was not correct.|

## Methods

|Name|Description|
|:---|:---|
|[ClearAnswer()](./expressxr.interaction.buttonquiz.quizbutton.clearanswer.md)|Removes any information shown on this button.|
|[DisplayAnswer(string,GameObject,bool)](./expressxr.interaction.buttonquiz.quizbutton.displayanswer.md)|Displays an answer using the provided information and removes the old one. If no information is provided will disable the button. This may only happen  during differing-answers-multiple-choice-quizzes.|
|[GetTriggerTimerValue()](./expressxr.interaction.buttonquiz.quizbutton.gettriggertimervalue.md)|The time in milliseconds since the last reset of the trigger timer.|
|[GiveMultipleChoiceFeedback()](./expressxr.interaction.buttonquiz.quizbutton.givemultiplechoicefeedback.md)|Used to find out if the button was toggled correct for a multiple choice quiz.|
|[PlayAnsweredCorrectSound()](./expressxr.interaction.buttonquiz.quizbutton.playansweredcorrectsound.md)|Plays the `answeredCorrectSound`, if assigned.|
|[PlayAnsweredIncorrectSound()](./expressxr.interaction.buttonquiz.quizbutton.playansweredincorrectsound.md)|Plays the `answeredIncorrectSound`, if assigned.|
|[RestartTriggerTimer()](./expressxr.interaction.buttonquiz.quizbutton.restarttriggertimer.md)|Resets the timer measuring the time until the button was pressed to give an answer. Will be automatically called when displaying a new answer (`DisplayAnswer()` is called).|

## Properties

|Name|Description|
|:---|:---|
|[AnsweredCorrectSound](./expressxr.interaction.buttonquiz.quizbutton.answeredcorrectsound.md)|Sound played when the button pressed with a correct answer.|
|[AnsweredIncorrectSound](./expressxr.interaction.buttonquiz.quizbutton.answeredincorrectsound.md)|Sound played when the button pressed with an incorrect answer.|
|[AnswerObject](./expressxr.interaction.buttonquiz.quizbutton.answerobject.md)|The prefab that is attached to the `feedbackObjectSocket` as answer option.|
|[AnswerText](./expressxr.interaction.buttonquiz.quizbutton.answertext.md)|The string displayed as the answer.|
|[CorrectChoice](./expressxr.interaction.buttonquiz.quizbutton.correctchoice.md)|If the question currently displayed is correct.|
|[FeedbackDisabled](./expressxr.interaction.buttonquiz.quizbutton.feedbackdisabled.md)|If feedback should be given when pressing the button.|
|[InvertedFeedback](./expressxr.interaction.buttonquiz.quizbutton.invertedfeedback.md)|If the feedback should be inverted (if feedback is given).|
|[OverrideInputDisabledEvents](./expressxr.interaction.buttonquiz.quizbutton.overrideinputdisabledevents.md)|Used to not emit inputDisabled Events after an answer was given.|

