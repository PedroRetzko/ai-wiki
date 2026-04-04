# GameOptions

Class in [ExPresSXR.Misc.Options](./expressxr.misc.options.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


!ATTENTION! This is just a demo implementation with demo values. You'll need to adjust this class to your needs.
Also keep in mind that this is not a full save system, rather lets you store some simple values easily.


```csharp
public class GameOptions : MonoBehaviour
```

## Enums

|Name|Description|
|:---|:---|
|[ExperienceType](./expressxr.misc.options.gameoptions.experiencetype.md)|Available types of experiences.|
|[GameOptionConditionals](./expressxr.misc.options.gameoptions.gameoptionconditionals.md)|Add boolean values here to be used with GameOptionsConditionalElement. Make sure to add a return value in GetValueOfConditional() too.|

## Fields

|Name|Description|
|:---|:---|
|[EXPRESSXR_MADE_WITH_NAME](./expressxr.misc.options.gameoptions.expressxr_made_with_name.md)|Constant for checking if a game was made with ExPresS XR.|
|[MADE_WITH_PLAYER_PREF](./expressxr.misc.options.gameoptions.made_with_player_pref.md)|Key for the made with value.|
|[SELECTED_EXPERIENCE_PLAYER_PREF](./expressxr.misc.options.gameoptions.selected_experience_player_pref.md)|Key for the selected player experience.|
|[SUBTITLES_PLAYER_PREF](./expressxr.misc.options.gameoptions.subtitles_player_pref.md)|Key for storing if subtitles should be enabled.|

## Methods

|Name|Description|
|:---|:---|
|[GetValueOfConditional(GameOptionConditionals)](./expressxr.misc.options.gameoptions.getvalueofconditional.md)|Returns the conditional value saved in the PlayerPrefs.|

## Properties

|Name|Description|
|:---|:---|
|[MadeWith](./expressxr.misc.options.gameoptions.madewith.md)|Stores simple strings (floats and ints are possible too).|
|[MadeWithExPresSXR](./expressxr.misc.options.gameoptions.madewithexpressxr.md)|Values can be converted to booleans like this.|
|[SelectedExperience](./expressxr.misc.options.gameoptions.selectedexperience.md)|Enum values must be converted to integers.|
|[SelectedExperienceType](./expressxr.misc.options.gameoptions.selectedexperiencetype.md)|The actual enums can still be used in code like this.|
|[SubtitlesEnabled](./expressxr.misc.options.gameoptions.subtitlesenabled.md)|Storing booleans as 0 and 1 integers.|

