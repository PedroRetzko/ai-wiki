# Quiz Utility

*class in ExPresSXR.Interaction.ButtonQuiz*

## Description

Helper class for the button quiz.

## Members

### Public Methods

- `int[] GenerateIdentityArray(int length)`: Generates an array with size equal `length` where every element holds its index, i.e. [0, 1, 2, ..., length]
- `int[] Shuffle(int[] array)`: Shuffles and array using a Fisher-Yates-Shuffle.
- `int GetNumAnswersForQuestion(ButtonQuizConfig config, ButtonQuizQuestion question)`: Returns the number of answers for a question.
- `int[] GetAnswerPermutation(ButtonQuizConfig config, ButtonQuizQuestion question)`: Get a permuation of the valid answers of a question. Indices of unused answer indices will be set to -1.
- `string MakeStreamingAssetsVideoPath(string filePath)`: Converts a relative path to a StreamingAssets-Path whilst ensuring the path refers to an `.mp4` or `.mov` video file.

## Constants

- `string QUESTION_CSV_HEADER_STRING`: A CSV-header that can be used when storing all values of this config (via `GetCsvExportValues()`): "questionIdx;questionVideo;questionObject;questionText;answerObject0;answerObject1;answerObject2;answerObject3;answerText0;answerText1;answerText2;answerText3;correctAnswers0;correctAnswers1;correctAnswers2;correctAnswers3;feedbackVideo;feedbackObject;feedbackText"
