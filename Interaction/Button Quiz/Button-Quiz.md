# Button Quiz
*class in ExPresSXR.Interaction.ButtonQuiz / Extends MonoBehavior*  
*Use SetupDialog at "ExPresS XR/Button Quiz Setup" to create*

## Description

Represents a configurable quiz where answers are given by pressing buttons.

It is greatly advised to create and edit the quiz and config exclusively via SetupDialog at ExPresS XR/Tutorial Button Quiz.

An detailed description of the config can be found at `QuizConfig`.

If the answers allow the type GameObject and those Game Objects are `GrabInteractables` they can be picked up.

When used together with the `DataGatherer` most information can be exported using the CSV-save getter-methods.
Selecting Getters with multiple exported columns will automatically set the correct header for the `DataGatheringBinding`.
The trigge for exporting should be the `ButtonQuiz.OnAnswerGiven`-Event, calling the `DataGatherer`'s `ExportNewCSVLine()`-method.

## Members

### Public Properties

- `QuizConfig config`: The QuizSetupConfig that hold all question and general config to be exported.
- `float quizUndergoing`: (readonly) Can be used to check if a quiz is currently undergoing.
- `string latestChosenAnswersIdxs`: (readonly) *Please use the getter-functions to get CSV-save values.* The string representation of the idx (or many if multiple choice) of the latest chosen answer relative to the order in `config.questions`.
- `int[] latestAnswersPermutation`: (readonly) *Please use the getter-functions to get CSV-save values.* The permutation of the answers on the buttons from the current/latest question.
- `float latestAnswerPressTime`: (readonly) *Please use the getter-functions to get CSV-save values.* The duration in which an answer was given in milliseconds.
- `string latestFeedbackText`: (readonly) *Please use the getter-functions to get CSV-save values.* Returns the text that was shown as latest feedback.
- `GameObjects[] latestFeedbackObjects`: (readonly) *Please use the getter-functions to get CSV-save values.* Returns an array of GameObjects that were shown as latest feedback.
- `string latestFeedbackVideo`: (readonly) *Please use the getter-functions to get CSV-save values.* Returns the name of the latest video clip played as feedback.
- `int _quizPlaythroughNumber = 0`: (readonly) *Please use the getter-functions to get CSV-save values.* Returns how often the quiz was played since the app was started.

### Editor Properties

- `bool _startOnAwake`: If true the Quiz will be started on awake. Else it can be started by calling `StartQuiz` or via the inspector.
- `string _showResultTextPrefix`: Displays the Prefix `RESULT_TEXT_PREFIX = "Correct Answer was: \n"`
- `string _showQuizCompletedText`: Displays the text `DEFAULT_QUIZ_COMPLETED_TEXT = "Quiz Completed"` in the `_displayText` (if exists) after the quiz was completed. Does not require a `_afterQuizMenu`.
- `bool _canRestartFromAfterQuizDialog`: Allows restarting the quiz in the AfterQuizMenu if `afterQuizMenu` is set and it contains a Button with the name "Restart Button".
- `QuizButton[] _buttons`: An array of size 4 containing all required QuizButtons (not the McConfirmButton). The required amount of buttons is determined by the amount of answer of the config.
- `McConfirmButton _mcConfirmButton`: A AutoXRMcConfirmButton that is used to confirm a choice (and only required) when the quiz is Multiple Choice.
- `TMP_Text _displayText`: A TMP_Text that is used to display all text questions and text feedback. Required when text is used for feedback or questions.
- `GameObject _displayAnchor`: A GameObject (usually empty) that is used as an attach point for all question and feedback GameObjects. Required when GameObjects are used for feedback or questions.
- `VideoPlayer _displayPlayer`: The VideoPlayer handling videos. Required when videos should be played as feedback or questions.
- `Canvas _afterQuizMenu`: A Canvas that is shown after the whole quiz was completed. Automatically sets up Buttons called "Close Button" to close this menu and Buttons called "Restart Button" to restart the quiz if `_canRestartFromAfterQuizDialog` is set.

### Public Methods

- `void StartQuiz()`: may be used to (re-)start the quiz if setup correctly. Calling the method will trigger the `OnAnswerGiven`-UnityEvent.
- `void StopQuiz()`: may be used to stop the quiz at any time. Calling the method will trigger the `OnQuizCompleted`-UnityEvent.
- `bool IsSetupValid(QuizSetupConfig config, AutoXRQuizButton[] buttons, AutoXRMcConfirmButton mcConfirmButton,
                            TMP_Text displayText, GameObject displayAnchor, VideoPlayer displayPlayer, Canvas afterQuizDialog)`: Can be used to check if the given parameters form a valid quiz. Will be called automatically when an quiz is started.
- `float GetQuizUnixStartTime()`: Gets the UNIX-timestamp of the start of the quiz.
- `int GetQuizPlaythroughNumber()`: Returns how often the quiz was played since the app was started.
- `float GetCurrentQuizUnixTimeMillisecondsDuration()`: Gets the duration of how long the quiz is currently running in milliseconds. If it is not running `-1f` is returned.
- `int GetCurrentQuestionIdx()`: Gets the index of the index of the current question specified in the config (e.g. `QuizQuestion.itemIdx`). Is only same as `GetCurrentQuestionNumber()` if questions are **not** shuffled.
- `string GetCurrentQuestionCsvExportValue()`: Returns a CSV-formatted string of all export values from the current QuizQuestion with header: `QuizQuestion.QUESTION_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.
- `int GetCurrentQuestionNumber()`: The number of of questions already shown. If the index of a question in the config (**not** shuffled) is needed use `GetCurrentQuestionIdx()`
- `bool IsQuizActive()`: Additional function returning the value of `quizUndergoing`.
- `float GetAnswerPressTime()`: The duration (in milliseconds) of how long it took to answer the previous question.
- `float GetAnswersPermutation()`: The permutation of the answers on the buttons from the current/latest question.
- `string GetChosenAnswersString()`: Returns a string representing the of the latest chosen answer.
- `string GetDisplayedFeedbackText()`: The text of the latest shown feedback.
- `string GetDisplayedFeedbackObjects()`: The GameObject of the latest shown feedback.
- `string GetDisplayedFeedbackVideo()`: The name of the VideoClip of the latest shown feedback.
- `string GetQuestionPermutationAsCsvString()`: The current permutation of questions (using the order in `config.question` as identity) array representation as a CSV-escaped string.
- `string GetConfigCsvExportValues()`: Returns a CSV-formatted string of all export values from the current QuizConfig with header: `QuizSetupConfig.CONFIG_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.
- `string GetAllQuestionsCsvExportValues()`: Returns a CSV-formatted string of all export values all QuizQuestions with header: `QuizQuestion.QUESTION_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.
- `string GetFullQuizCsvValues()`: Use this to get all values. Exports all values from the quiz as well as `GetConfigCsvExportValues()`and `GetAllQuestionsCsvExportValues()` with header: `TutorialButtonQuiz.FULL_QUIZ_CSV_HEADER`. The header will automatically be set as export path if the method was selected in the DataGatherer.


### Events

- `UnityEvent OnQuizStarted`: Will be emitted when the quiz is (re-)started.
- `UnityEvent OnAnswerGiven`: Will be emitted when an answer was given.
- `UnityEvent OnQuizCompleted`: Will be emitted when the quiz was completed or stopped manually by calling `StopQuiz()`.

## Constants

- `MIN_QUESTIONS`: The min amount of questions possible for a quiz.
- `NUM_ANSWERS`: Maximal number of answers in a quiz (and default size of most arrays).
- `DISPLAY_OBJECTS_SPACING`: Unity Units of the spacing when multiple GameObjects are displayed in the DisplayAnchor.
- `DEFAULT_FEEDBACK_DURATION`: Duration in seconds how long feedback is shown.
- `RESULT_TEXT_PREFIX`: The text "Correct Answer was: \n" that (if enabled) will be shown after an answer was given 
- `DEFAULT_QUIZ_COMPLETED_TEXT`: The text "Quiz Completed" that (if enabled) will be shown after the quiz was completed
- `FULL_QUIZ_CSV_HEADER`: The CSV-Header of all values that are exported when `GetFullQuizCsvValues()` is called. This value will automatically be set as export path if the method was selected in the DataGatherer.
