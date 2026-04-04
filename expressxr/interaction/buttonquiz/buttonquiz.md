# ButtonQuiz

Class in [ExPresSXR.Interaction.ButtonQuiz](./expressxr.interaction.buttonquiz.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Represents a configurable quiz where answers are given by pressing buttons.

It is advised to create and edit the quiz and config exclusively via SetupDialog at ExPresS XR/Tutorial Button Quiz.

A detailed description of the config can be found at `QuizConfig`.

If the answers allow the type GameObject and those Game Objects are `GrabInteractables` they can be picked up.

When used together with the `DataGatherer` most information can be exported using the CSV-save getter-methods.
Selecting one of the `*ExportValues()`-functions will automatically set the correct header for the `DataGatheringBinding`.
The trigger for exporting should be the `ButtonQuiz.OnAnswerGiven`-Event, calling the `DataGatherer`'s `ExportNewCSVLine()`-method.


```csharp
public class ButtonQuiz : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[AfterQuizMenu](./expressxr.interaction.buttonquiz.buttonquiz.afterquizmenu.md)|A Canvas that is shown after the whole quiz was completed. Automatically sets up Buttons called "Close Button" to close this menu  and Buttons called "Restart Button" to restart the quiz if `_canRestartFromAfterQuizDialog` is set.|
|[Buttons](./expressxr.interaction.buttonquiz.buttonquiz.buttons.md)|An array containing all required QuizButtons (not the McConfirmButton). The required amount of buttons is determined by the amount of answer of the config.|
|[DEFAULT_FEEDBACK_DURATION](./expressxr.interaction.buttonquiz.buttonquiz.default_feedback_duration.md)|Default duration in seconds the feedback is shown.|
|[DEFAULT_QUIZ_COMPLETED_TEXT](./expressxr.interaction.buttonquiz.buttonquiz.default_quiz_completed_text.md)|The text that (if enabled) will be shown after the quiz was completed.|
|[DISPLAY_OBJECTS_SPACING](./expressxr.interaction.buttonquiz.buttonquiz.display_objects_spacing.md)|Unity Units of the spacing when multiple GameObjects are displayed in the DisplayAnchor.|
|[DisplayAnchor](./expressxr.interaction.buttonquiz.buttonquiz.displayanchor.md)|A Transform that is used as an attach point for all question and feedback GameObjects. Required when GameObjects are used for feedback or questions.|
|[DisplayPlayer](./expressxr.interaction.buttonquiz.buttonquiz.displayplayer.md)|The VideoPlayer handling videos. Required when videos should be played as feedback or questions.|
|[DisplayText](./expressxr.interaction.buttonquiz.buttonquiz.displaytext.md)|A TMP_Text that is used to display all text questions and text feedback. Required when text is used for feedback or questions.|
|[DisplayVideoImage](./expressxr.interaction.buttonquiz.buttonquiz.displayvideoimage.md)|The RawImage used to display the videos played. Required when videos should be played as feedback or questions.|
|[McConfirmButton](./expressxr.interaction.buttonquiz.buttonquiz.mcconfirmbutton.md)|A McConfirmButton that is used to confirm a choice. Only required when the quiz is Multiple Choice.|
|[MIN_QUESTIONS](./expressxr.interaction.buttonquiz.buttonquiz.min_questions.md)|The minium number of questions possible for a quiz.|
|[NUM_ANSWERS](./expressxr.interaction.buttonquiz.buttonquiz.num_answers.md)|Maximal number of answers in a quiz (and default size of most arrays).|
|[NUM_CSV_EXPORT_COLUMNS](./expressxr.interaction.buttonquiz.buttonquiz.num_csv_export_columns.md)|Number of csv-columns of values returned the export functions.|
|[OnAnswerGiven](./expressxr.interaction.buttonquiz.buttonquiz.onanswergiven.md)|Will be emitted when an answer was given.|
|[OnQuizCompleted](./expressxr.interaction.buttonquiz.buttonquiz.onquizcompleted.md)|Will be emitted when the quiz was completed or stopped manually by calling `StopQuiz()`.|
|[OnQuizStarted](./expressxr.interaction.buttonquiz.buttonquiz.onquizstarted.md)|Will be emitted when the quiz is (re-)started.|

## Methods

|Name|Description|
|:---|:---|
|[GetAllQuestionsCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquiz.getallquestionscsvexportvalues.md)|Returns multi-line csv-string for exporting all questions of the quiz.|
|[GetConfigCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquiz.getconfigcsvexportvalues.md)|Returns the export values config currently used. If none was set, empty columns will be returned.|
|[GetConfigCsvExportValuesList()](./expressxr.interaction.buttonquiz.buttonquiz.getconfigcsvexportvalueslist.md)|Returns the export values config as list of objects. If none was set, a list of the same size will be returned.|
|[GetCurrentAskOrderIdx()](./expressxr.interaction.buttonquiz.buttonquiz.getcurrentaskorderidx.md)|Gets the index of the current question (not the latest answered) relative to the question permutation.|
|[GetCurrentQuestionCsvExportValue(char)](./expressxr.interaction.buttonquiz.buttonquiz.getcurrentquestioncsvexportvalue.md)|Returns csv-values of the currently displayed question.|
|[GetCurrentQuestionCsvExportValueList()](./expressxr.interaction.buttonquiz.buttonquiz.getcurrentquestioncsvexportvaluelist.md)|Returns a list of objects of the currently displayed question.|
|[GetCurrentQuestionIdx()](./expressxr.interaction.buttonquiz.buttonquiz.getcurrentquestionidx.md)|Gets the index of the current question (not the latest answered) specified in the config (i.e. `QuizQuestion.itemIdx`). Is only same as `GetCurrentQuestionNumber()` if questions are **not** shuffled.|
|[GetCurrentQuizUnixTimeMillisecondsDuration()](./expressxr.interaction.buttonquiz.buttonquiz.getcurrentquizunixtimemillisecondsduration.md)|Gets the duration of how long the quiz is currently running in milliseconds. If it is not running `-1.0f` is returned.|
|[GetFullQuizCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquiz.getfullquizcsvexportvalues.md)|Returns csv-values containing all important values of the quiz.|
|[GetFullQuizCsvExportValuesList()](./expressxr.interaction.buttonquiz.buttonquiz.getfullquizcsvexportvalueslist.md)|Returns a list of objects containing all important values of the quiz.|
|[GetFullQuizCsvHeader(char)](./expressxr.interaction.buttonquiz.buttonquiz.getfullquizcsvheader.md)|Returns the csv-header for the values returned by `GetFullQuizCsvExportValues()` as list of objects.|
|[GetFullQuizCsvHeaderList()](./expressxr.interaction.buttonquiz.buttonquiz.getfullquizcsvheaderlist.md)|Returns the csv-header for the values returned by `GetFullQuizCsvExportValues()` as a list of strings.|
|[GetLatestRoundDataExportValueList()](./expressxr.interaction.buttonquiz.buttonquiz.getlatestrounddataexportvaluelist.md)|Returns a list of objects of the latest answered question.|
|[GetLatestRoundDataExportValues(char)](./expressxr.interaction.buttonquiz.buttonquiz.getlatestrounddataexportvalues.md)|Returns csv-values of the latest answered question.|
|[GetQuestionPermutationAsCsvString()](./expressxr.interaction.buttonquiz.buttonquiz.getquestionpermutationascsvstring.md)|Returns the current question permutation as string.|
|[GetQuizUnixStartTime()](./expressxr.interaction.buttonquiz.buttonquiz.getquizunixstarttime.md)|Gets the UNIX-timestamp of the start of the quiz.|
|[Setup(ButtonQuizConfig,QuizButton[],McConfirmButton,TMP_Text,Transform,VideoPlayer,RawImage,Canvas)](./expressxr.interaction.buttonquiz.buttonquiz.setup.md)|Evaluates and sets everything up for the  quiz to be started. Will be called automatically when an quiz is started.|
|[StartQuiz()](./expressxr.interaction.buttonquiz.buttonquiz.startquiz.md)|May be used to (re-)start the quiz if setup correctly. Calling the method will trigger the `OnAnswerGiven`-UnityEvent.|
|[StopQuiz()](./expressxr.interaction.buttonquiz.buttonquiz.stopquiz.md)|May be used to stop the quiz at any time. Calling the method will trigger the `OnQuizCompleted`-UnityEvent.|

## Properties

|Name|Description|
|:---|:---|
|[Config](./expressxr.interaction.buttonquiz.buttonquiz.config.md)|The ButtonQuizConfig that hold all question and general config to be exported.|
|[CurrentAnswerPermutation](./expressxr.interaction.buttonquiz.buttonquiz.currentanswerpermutation.md)|Permutation of the answers of the current question. Requires the quiz to be set up and started.|
|[CurrentQuestion](./expressxr.interaction.buttonquiz.buttonquiz.currentquestion.md)|Reference to the current question. Requires the quiz to be set up and started.|
|[CurrentQuestionIdx](./expressxr.interaction.buttonquiz.buttonquiz.currentquestionidx.md)|Index of the current question relative the the un-permuted question array. Requires the quiz to be set up.|
|[LatestRoundData](./expressxr.interaction.buttonquiz.buttonquiz.latestrounddata.md)|Information about the latest question answered. Requires the quiz to be set up and one answer to be given.|
|[NumQuestions](./expressxr.interaction.buttonquiz.buttonquiz.numquestions.md)|Number of questions of the quiz. Requires the quiz to be set up.|
|[QuestionPermutation](./expressxr.interaction.buttonquiz.buttonquiz.questionpermutation.md)|Permutation for the question of the current playthrough of the quiz. Requires the quiz to be set up.|
|[Questions](./expressxr.interaction.buttonquiz.buttonquiz.questions.md)|Reference to the questions of the quiz. Requires the quiz to be set up.|
|[QuizPlaythroughNumber](./expressxr.interaction.buttonquiz.buttonquiz.quizplaythroughnumber.md)|How often the quiz was played since the app was started.|
|[QuizStartTime](./expressxr.interaction.buttonquiz.buttonquiz.quizstarttime.md)|Start (Unix-)time of the current playthrough. Requires the quiz to be set up.|
|[QuizUndergoing](./expressxr.interaction.buttonquiz.buttonquiz.quizundergoing.md)|Can be used to check if a quiz is currently undergoing.|

