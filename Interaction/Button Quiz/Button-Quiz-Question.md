# Button Quiz Question

*class in ExPresSXR.Interaction.ButtonQuiz*

## Description

Serializable class representing a question in the TutorialButtonQuiz.

Besides being able to store question, answer and feedback values it also features methods for retrieving them using a QuizConfig.

## Members

### Public Static Properties

- `string emptyCsvExportValues`: Returns an empty CSV string matching the column count of QUESTION_CSV_HEADER_STRING.

### Public Properties

- `int itemIdx`: The index of the question. It is recommended that it is the same as it's index in the `QuizConfig.question` it is contained in. Will be automatically set when editing via the SetupDialog.
- `VideoClip questionVideo`: The video shown as question.
- `GameObject questionObject`: The GameObject shown as question.
- `string questionText`: The text shown as question.
- `GameObject[] answerObjects`: An array of size 4 holding the GameObjects shown as answer option on a QuizButton.
- `string[] answerTexts`: An array of size 4 holding the strings shown as answer option on a QuizButton.
- `bool[] correctAnswers`: An array of 4 booleans where true marks ans answer and their associated text and GameObject as correct.
- `VideoClip feedbackVideo`: The video shown as feedback.
- `GameObject feedbackObject`: The GameObject shown as feedback.
- `string feedbackText`: The text shown as feedback.

### Public Methods

- `string GetFeedbackText(ButtonQuizConfig config)`: Generates a feedback text as specified by the config.
- `GameObject[] GetFeedbackGameObjects(ButtonQuizConfig config)`: Generates an array feedback GameObject as specified by the config.
- `VideoClip GetFeedbackVideo(ButtonQuizConfig config)`: Returns a feedback video clip as specified by the config (if exists).
- `string GetCsvExportValues()`: Returns a CSV-formatted string of all export values from this QuizConfig with header: `QuizSetupConfig.CONFIG_CSV_HEADER_STRING`. The header will automatically be set as export path if the method was selected in the DataGatherer.

## Constants

- `string QUESTION_CSV_HEADER_STRING`: A CSV-header that can be used when storing all values of this config (via `GetCsvExportValues()`): "questionIdx;questionVideo;questionObject;questionText;answerObject0;answerObject1;answerObject2;answerObject3;answerText0;answerText1;answerText2;answerText3;correctAnswers0;correctAnswers1;correctAnswers2;correctAnswers3;feedbackVideo;feedbackObject;feedbackText"
