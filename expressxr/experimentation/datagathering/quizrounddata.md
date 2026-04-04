# QuizRoundData

Class in [ExPresSXR.Experimentation.DataGathering](./expressxr.experimentation.datagathering.md)

Inherits from `System.Object`

## Summary


A data wrapper for exporting relevant data when answering the relevant data after answering a button quiz question.  


```csharp
public class QuizRoundData
```

## Fields

|Name|Description|
|:---|:---|
|[NUM_CSV_EXPORT_COLUMNS](./expressxr.experimentation.datagathering.quizrounddata.num_csv_export_columns.md)|Number of csv columns exported.|

## Methods

|Name|Description|
|:---|:---|
|[Create(ButtonQuizQuestion,QuizButton[],McConfirmButton,ButtonQuizConfig,int[],int,string,GameObject[],VideoClip,string)](./expressxr.experimentation.datagathering.quizrounddata.create.md)|Creates a new QuizRoundData object for the current quiz round, calculating all necessary data.|
|[GetCsvExportValues(char)](./expressxr.experimentation.datagathering.quizrounddata.getcsvexportvalues.md)|Returns an exportable string representing multiple CSV columns representing the data stored in the class. Contains `NUM_CSV_EXPORT_COLUMNS` columns.|
|[GetCsvExportValuesList()](./expressxr.experimentation.datagathering.quizrounddata.getcsvexportvalueslist.md)|Returns a list representing of the data stored in the class. Contains `NUM_CSV_EXPORT_COLUMNS` entries.|
|[GetEmptyCsvExportValues(char)](./expressxr.experimentation.datagathering.quizrounddata.getemptycsvexportvalues.md)|Provides a string of empty columns for the quiz data. Used to maintain no mess up the format when exporting but no QuizRoundData was created.  Contains `NUM_CSV_EXPORT_COLUMNS` columns.|
|[GetQuizRoundCsvHeader(char)](./expressxr.experimentation.datagathering.quizrounddata.getquizroundcsvheader.md)|Provides a string representing the CSV headers for the data provided when exported. Contains `NUM_CSV_EXPORT_COLUMNS` columns.|
|[GetQuizRoundCsvHeaderList()](./expressxr.experimentation.datagathering.quizrounddata.getquizroundcsvheaderlist.md)|Provides a list of the headers for the data provided when exported. Contains `NUM_CSV_EXPORT_COLUMNS` entries.|

## Properties

|Name|Description|
|:---|:---|
|[AnswerChosen](./expressxr.experimentation.datagathering.quizrounddata.answerchosen.md)|Answers (=buttons) chosen this round.|
|[AnswerChosenString](./expressxr.experimentation.datagathering.quizrounddata.answerchosenstring.md)|Represents `AnswersChosen` as string (i.e. `[false, false, true, false]`) for easier export.|
|[AnswerCorrect](./expressxr.experimentation.datagathering.quizrounddata.answercorrect.md)|If the question was answered correctly this round.|
|[AnswerPermutation](./expressxr.experimentation.datagathering.quizrounddata.answerpermutation.md)|Permutation of the answers this round.|
|[AnswerPermutationString](./expressxr.experimentation.datagathering.quizrounddata.answerpermutationstring.md)|Represents `AnswerPermutation` as string (i.e. `[1, 3, 2, 0]`) for easier export.|
|[AnswerPressTime](./expressxr.experimentation.datagathering.quizrounddata.answerpresstime.md)|Time to answer this round.|
|[AskOrderIdx](./expressxr.experimentation.datagathering.quizrounddata.askorderidx.md)|The index of the current question (not the latest answered) relative to the question permutation.|
|[FeedbackObjects](./expressxr.experimentation.datagathering.quizrounddata.feedbackobjects.md)|Feedback object shown this round.|
|[FeedbackObjectsString](./expressxr.experimentation.datagathering.quizrounddata.feedbackobjectsstring.md)|Represents the names `FeedbackObjects` (i.e. `["Foo", "Bar", "Fizz", "Buzz"]`) as string for easier export.|
|[FeedbackText](./expressxr.experimentation.datagathering.quizrounddata.feedbacktext.md)|Feedback text shown this round.|
|[FeedbackVideo](./expressxr.experimentation.datagathering.quizrounddata.feedbackvideo.md)|Feedback video shown this round.|
|[FeedbackVideoString](./expressxr.experimentation.datagathering.quizrounddata.feedbackvideostring.md)|Feedback video name shown this round.|
|[FeedbackVideoUrl](./expressxr.experimentation.datagathering.quizrounddata.feedbackvideourl.md)|Feedback videoUrl shown this round.|
|[FirstPressedButtonIdx](./expressxr.experimentation.datagathering.quizrounddata.firstpressedbuttonidx.md)|First button pressed of a multiple choice quiz this round. Will be the button pressed to answer when using single choice.|
|[Question](./expressxr.experimentation.datagathering.quizrounddata.question.md)|Question answered this round.|
|[QuestionIdx](./expressxr.experimentation.datagathering.quizrounddata.questionidx.md)|The index of the current question relative the the quiz config (i.e. question.ItemIdx).|
|[quizRoundCsvHeader](./expressxr.experimentation.datagathering.quizrounddata.quizroundcsvheader.md)|CSV header when exporting the the class.|

