# Button Quiz Config

*struct in ExPresSXR.Interaction.ButtonQuiz*  
*Use SetupDialog at ExPresS XR/Tutorial Button Quiz to create, edit and store*

## Description

The serializable config that can be used to store a quiz.
It contains basic information about the type and the question in for of an array of `QuizQuestions`.

## Members

### Public Static Properties

- `string emptyCsvExportValues`: Returns an empty CSV string matching the column count of CONFIG_CSV_HEADER_STRING.

### Public Properties

- `QuizMode quizMode`: The mode of the quiz either SingleChoice or MultipleChoice.
- `QuestionOrdering questionOrdering`: The ordering either Ordered (order of in `questions`) or Randomize.
- `AnswersAmount answersAmount`: Number of answer (and required buttons) One, Two, Three, Four or Differing.
- `QuestionType questionType`: The type of questions (what is displayed) either Object, Text, Video or DifferingTypes (any of the first three).
- `AnswerType answerType`: The type of answers (what is displayed *on* the buttons) either Object, Text or DifferingTypes (any of the first two).
- `FeedbackMode feedbackMode`: The type of feedback (what is displayed) either ShowAnswers, Object, Text, Video or DifferingTypes (any of the first three).
- `FeedbackType feedbackType`: What feedback (correct or incorrect) is shown either None, Always Right, Always Wrong or Random.
- `QuizQuestion[] questions`: Either None or OnlyAnswers. If the answers allow the type GameObject and those Game Objects are `GrabInteractables` they can be picked up.

### Public Methods

- `string GetCsvExportValues()`: Returns a CSV-formatted string of all export values from this QuizConfig with header: `QuizSetupConfig.CONFIG_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.
- `string GetAllQuestionsCsvExportValues()`: Returns a CSV-formatted string of all export values all QuizQuestions with header: `QuizQuestion.QUESTION_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.

## Constants

- `string CONFIG_CSV_HEADER_STRING`: A CSV-header that can be used when storing all values of this config (via `GetCsvExportValues()`): "quizMode;questionOrdering;answersAmount;answersOrdering;questionType;answerType;feedbackMode;feedbackType"
- `string DEFAULT_FEEDBACK_PREFIX = "Correct Answer was:"`: A CSV-header that can be used when storing all values of this config (via `GetCsvExportValues()`): "quizMode,questionOrdering,answersAmount,questionType,answerType,feedbackMode,feedbackType,objectInspectionOption"

## Enums

- `QuizMode`: The mode of the quiz either SingleChoice or MultipleChoice.
- `QuestionOrdering`: The ordering of the questions, either Ordered (order of in `questions`) or Randomize.
- `AnswersAmount`: Number of answer (and required buttons) One, Two, Three, Four or Differing.
- `AnswerOrdering`: The ordering of answers on the buttons, either Ordered (order within the answer arrays) or Randomize.
- `QuestionType`: The type of questions (what is displayed) either Object, Text, Video or DifferingTypes (any of the first three).
- `AnswerType`: The type of answers (what is displayed *on* the buttons) either Object, Text or DifferingTypes (any of the first two).
- `FeedbackMode`: The type of feedback (what is displayed) either ShowAnswers, Object, Text, Video or DifferingTypes (any of the first three).
- `FeedbackType`: What feedback (correct or incorrect) is shown either None, Always Right, Always Wrong or Random.