# QuizUtility.MakeStreamingAssetsVideoPath(string)

Method in [QuizUtility](./expressxr.interaction.buttonquiz.quizutility.md)

## Summary


Converts a relative path to a StreamingAssets-Path whilst ensuring the path refers to an `.mp4` or `.mov` video file.


```csharp
public static string MakeStreamingAssetsVideoPath(string filePath)
```

## Parameters

|Name|Description|
|:---|:---|
|`string` filePath|Relative path in the StreamingAssets-Folder|

## Returns

A path relative to 'Application.streamingAssetsPath'.

