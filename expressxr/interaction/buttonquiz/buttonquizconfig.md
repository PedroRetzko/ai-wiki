# ButtonQuizConfig

Class in [ExPresSXR.Interaction.ButtonQuiz](./expressxr.interaction.buttonquiz.md)

Inherits from `UnityEngine.ScriptableObject`

## Summary


Holds the config of a quiz to allow serialization.
It contains basic information about the type and the question in for of an array of `QuizQuestions`.


```csharp
public class ButtonQuizConfig : ScriptableObject
```

## Fields

|Name|Description|
|:---|:---|
|[AnswerOrdering](./expressxr.interaction.buttonquiz.buttonquizconfig.answerordering.md)|The type of questions (what is displayed). Either Object, Text, Video or DifferingTypes (any of the first three).|
|[AnswersAmount](./expressxr.interaction.buttonquiz.buttonquizconfig.answersamount.md)|Number of answer (and required buttons). Either One, Two, Three, Four or Differing.|
|[AnswerType](./expressxr.interaction.buttonquiz.buttonquizconfig.answertype.md)|The type of answers (what is displayed *on* the buttons). Either Object, Text or DifferingTypes (any of the first two).|
|[DEFAULT_FEEDBACK_PREFIX](./expressxr.interaction.buttonquiz.buttonquizconfig.default_feedback_prefix.md)|Default prefix to be added to the feedback.|
|[FeedbackMode](./expressxr.interaction.buttonquiz.buttonquizconfig.feedbackmode.md)|The type of feedback (what is displayed). Either ShowAnswers, Object, Text, Video or DifferingTypes (any of the first three).|
|[FeedbackPrefixEnabled](./expressxr.interaction.buttonquiz.buttonquizconfig.feedbackprefixenabled.md)|If enabled, will add the `feedbackPrefixText` (plus a '\n') to every feedback.|
|[FeedbackPrefixText](./expressxr.interaction.buttonquiz.buttonquizconfig.feedbackprefixtext.md)|The prefix added to every feedback if `feedbackPrefixEnabled` is enabled.|
|[FeedbackType](./expressxr.interaction.buttonquiz.buttonquizconfig.feedbacktype.md)|What feedback (correct or incorrect) is shown. Either None, Always Right, Always Wrong or Random.|
|[NUM_CSV_EXPORT_COLUMNS](./expressxr.interaction.buttonquiz.buttonquizconfig.num_csv_export_columns.md)|Number of csv-columns of values returned the export functions.|
|[QuestionOrdering](./expressxr.interaction.buttonquiz.buttonquizconfig.questionordering.md)|The ordering of the questions. Either Ordered (order of in `questions`) or Randomize.|
|[Questions](./expressxr.interaction.buttonquiz.buttonquizconfig.questions.md)|The questions that need to be answered to complete the quiz.   If `questionOrdering` is set to `Ordered`, the questions are displayed in the order of the array.|
|[QuestionType](./expressxr.interaction.buttonquiz.buttonquizconfig.questiontype.md)|The type of questions (what is displayed). Either Object, Text, Video or DifferingTypes (any of the first three).|
|[QuizMode](./expressxr.interaction.buttonquiz.buttonquizconfig.quizmode.md)|The mode of the quiz. Either SingleChoice or MultipleChoice.|

## Methods

|Name|Description|
|:---|:---|
|[GetAllQuestionsCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquizconfig.getallquestionscsvexportvalues.md)|Returns a CSV-formatted string of all export values all QuizQuestions with header: `QuizQuestion.GetQuestionCsvHeader()`.|
|[GetConfigCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquizconfig.getconfigcsvexportvalues.md)|Returns the configuration data of this config as csv-string.|
|[GetConfigCsvExportValuesList()](./expressxr.interaction.buttonquiz.buttonquizconfig.getconfigcsvexportvalueslist.md)|Returns the configuration data of this config as list of objects.|
|[GetConfigCsvHeader(char)](./expressxr.interaction.buttonquiz.buttonquizconfig.getconfigcsvheader.md)|Returns the csv header of the config. The header is: "quizMode,questionOrdering,answersAmount,answersOrdering,questionType,answerType,feedbackMode,feedbackType"|
|[GetConfigCsvHeaderList()](./expressxr.interaction.buttonquiz.buttonquizconfig.getconfigcsvheaderlist.md)|Returns the csv header of the config as a list of objects.|
|[GetEmptyCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquizconfig.getemptycsvexportvalues.md)|Returns an empty CSV string matching the column count of NUM_CSV_EXPORT_COLUMNS.|

## Properties

|Name|Description|
|:---|:---|
|[UsedFeedbackPrefix](./expressxr.interaction.buttonquiz.buttonquizconfig.usedfeedbackprefix.md)|The exact prefix added to every question (including a new line). Returns an empty string if no prefix should be added.|

