# ButtonQuizQuestion

Class in [ExPresSXR.Interaction.ButtonQuiz](./expressxr.interaction.buttonquiz.md)

Inherits from `System.Object`

## Summary


Serializable class representing a question in the TutorialButtonQuiz.

Besides being able to store question, answer and feedback values it also features methods for retrieving them using a QuizConfig.


```csharp
public class ButtonQuizQuestion
```

## Constructors

|Name|Description|
|:---|:---|
|[ButtonQuizQuestion(int,VideoClip,string,GameObject,string,GameObject[],string[],bool[],VideoClip,string,GameObject,string)](./expressxr.interaction.buttonquiz.buttonquizquestion..ctor.md)|Contructor for a ButtonQuizQuestion.|

## Fields

|Name|Description|
|:---|:---|
|[AnswerObjects](./expressxr.interaction.buttonquiz.buttonquizquestion.answerobjects.md)|An array of size 4 holding the GameObjects shown as answer option on a QuizButton.|
|[AnswerTexts](./expressxr.interaction.buttonquiz.buttonquizquestion.answertexts.md)|An array of size 4 holding the strings shown as answer option on a QuizButton.|
|[CorrectAnswers](./expressxr.interaction.buttonquiz.buttonquizquestion.correctanswers.md)|An array of 4 booleans where true marks ans answer and their associated text and GameObject as correct.|
|[FeedbackObject](./expressxr.interaction.buttonquiz.buttonquizquestion.feedbackobject.md)|The video url (link to the 'StreamingAsset/'-folder) shown as feedback.  Will be overwritten by `feedbackVideo`.|
|[FeedbackText](./expressxr.interaction.buttonquiz.buttonquizquestion.feedbacktext.md)|The text shown as feedback.|
|[FeedbackVideo](./expressxr.interaction.buttonquiz.buttonquizquestion.feedbackvideo.md)|The video shown as feedback.|
|[FeedbackVideoUrl](./expressxr.interaction.buttonquiz.buttonquizquestion.feedbackvideourl.md)|The GameObject shown as feedback. Has higher priority than the `videoUrl`.|
|[ItemIdx](./expressxr.interaction.buttonquiz.buttonquizquestion.itemidx.md)|The index of the question. It should be the same as it's index in the `QuizConfig.question` it is contained in. Will be automatically set when editing via the SetupDialog.|
|[NUM_CSV_EXPORT_COLUMNS](./expressxr.interaction.buttonquiz.buttonquizquestion.num_csv_export_columns.md)|Number of csv-columns of values returned the export functions.|
|[QuestionObject](./expressxr.interaction.buttonquiz.buttonquizquestion.questionobject.md)|The GameObject shown as question.|
|[QuestionText](./expressxr.interaction.buttonquiz.buttonquizquestion.questiontext.md)|The text shown as question.|
|[QuestionVideo](./expressxr.interaction.buttonquiz.buttonquizquestion.questionvideo.md)|The video clip shown as question. Has higher priority than the `videoUrl`.|
|[QuestionVideoUrl](./expressxr.interaction.buttonquiz.buttonquizquestion.questionvideourl.md)|The video url (link to the 'StreamingAsset/'-folder) shown as question. Will be overwritten by `questionVideo`.|

## Methods

|Name|Description|
|:---|:---|
|[GetEmptyCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquizquestion.getemptycsvexportvalues.md)|Returns an empty CSV string matching the column count of NUM_CSV_EXPORT_COLUMNS.|
|[GetFeedbackGameObjects(ButtonQuizConfig)](./expressxr.interaction.buttonquiz.buttonquizquestion.getfeedbackgameobjects.md)|Generates an array feedback GameObject as specified by the config.|
|[GetFeedbackText(ButtonQuizConfig)](./expressxr.interaction.buttonquiz.buttonquizquestion.getfeedbacktext.md)|Generates a feedback text as specified by the config.|
|[GetFeedbackVideo(ButtonQuizConfig)](./expressxr.interaction.buttonquiz.buttonquizquestion.getfeedbackvideo.md)|Returns a feedback video clip as specified by the config (if exists).|
|[GetFeedbackVideoUrl(ButtonQuizConfig)](./expressxr.interaction.buttonquiz.buttonquizquestion.getfeedbackvideourl.md)|Returns a feedback video url as specified by the config (if exists).|
|[GetQuestionCsvExportValues(char)](./expressxr.interaction.buttonquiz.buttonquizquestion.getquestioncsvexportvalues.md)|Returns the csv header of the question as csv-string.|
|[GetQuestionCsvExportValuesList()](./expressxr.interaction.buttonquiz.buttonquizquestion.getquestioncsvexportvalueslist.md)|Returns the question data of this config as list of objects.|
|[GetQuestionCsvHeader(char)](./expressxr.interaction.buttonquiz.buttonquizquestion.getquestioncsvheader.md)|Returns the csv header of the question.|
|[GetQuestionCsvHeaderList()](./expressxr.interaction.buttonquiz.buttonquizquestion.getquestioncsvheaderlist.md)|Returns the csv header of the question as a list of objects.|

