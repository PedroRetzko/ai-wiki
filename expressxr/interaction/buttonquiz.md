# ExPresSXR.Interaction.ButtonQuiz Namespace

## Summary

Classes for the button quiz.


## Classes

|Name|Description|
|:---|:---|
|[ButtonQuiz](./expressxr.interaction.buttonquiz.buttonquiz.md)|Represents a configurable quiz where answers are given by pressing buttons.  It is advised to create and edit the quiz and config exclusively via SetupDialog at ExPresS XR/Tutorial Button Quiz.  A detailed description of the config can be found at `QuizConfig`.  If the answers allow the type GameObject and those Game Objects are `GrabInteractables` they can be picked up.  When used together with the `DataGatherer` most information can be exported using the CSV-save getter-methods. Selecting one of the `*ExportValues()`-functions will automatically set the correct header for the `DataGatheringBinding`. The trigger for exporting should be the `ButtonQuiz.OnAnswerGiven`-Event, calling the `DataGatherer`'s `ExportNewCSVLine()`-method.|
|[ButtonQuizConfig](./expressxr.interaction.buttonquiz.buttonquizconfig.md)|Holds the config of a quiz to allow serialization. It contains basic information about the type and the question in for of an array of `QuizQuestions`.|
|[ButtonQuizQuestion](./expressxr.interaction.buttonquiz.buttonquizquestion.md)|Serializable class representing a question in the TutorialButtonQuiz.  Besides being able to store question, answer and feedback values it also features methods for retrieving them using a QuizConfig.|
|[McConfirmButton](./expressxr.interaction.buttonquiz.mcconfirmbutton.md)|An expansion of `BaseButton` representing the Button that is used when confirming a answer `TutorialButtonQuiz` when in MultipleChoiceMode.|
|[QuizButton](./expressxr.interaction.buttonquiz.quizbutton.md)|An expansion of `BaseButton` representing the Button that is used when answering a `TutorialButtonQuiz`.  It is able to display answer options in the form of text and GameObject that will hover above the press anchor. In order to display the GameObjects it is advised to create a Prefab. Also move them a bit up on the y-axis and if they should be made interactable add a `XRGrabInteractable` to it.  Most logic is restricted to non-Toggle-Mode as Toggle-Mode is used when the quiz is in MultipleChoice-Mode. If in MultipleChoice-Mode the button will be automatically set to Toggle-Mode and the feedback is handled via an extra (See `McConfirmButton`).  When pressed the events `OnPressedCorrect` and `OnPressedIncorrect` are invoked to notify if the button was pressed correctly or not.|
|[QuizUtility](./expressxr.interaction.buttonquiz.quizutility.md)|Helper class for the button quiz.|
|[SetupValidator](./expressxr.interaction.buttonquiz.setupvalidator.md)|Helper class for validating the button quiz.|

## Enums

|Name|Description|
|:---|:---|
|[AnswerOrdering](./expressxr.interaction.buttonquiz.answerordering.md)|The ordering of the questions. Either Ordered (order of in `questions`) or Randomize.|
|[AnswersAmount](./expressxr.interaction.buttonquiz.answersamount.md)|The number of answers.|
|[AnswerType](./expressxr.interaction.buttonquiz.answertype.md)|The type of answers (what can be selected).|
|[FeedbackMode](./expressxr.interaction.buttonquiz.feedbackmode.md)|The type of feedback provided after answering a question.|
|[FeedbackType](./expressxr.interaction.buttonquiz.feedbacktype.md)|How feedback is displayed.|
|[QuestionOrdering](./expressxr.interaction.buttonquiz.questionordering.md)|The ordering of the questions. Either Ordered (order of in `questions`) or Randomize.|
|[QuestionType](./expressxr.interaction.buttonquiz.questiontype.md)|The type of questions (what is displayed).|
|[QuizMode](./expressxr.interaction.buttonquiz.quizmode.md)|The mode of the quiz. Either SingleChoice or MultipleChoice.|

