# Score Manager

*class in ExPresSXR.Minigames.Archery.GameLogic / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Implements the basic logic of an arrow game, starting the timer, registering the score managers and starting the spawners.  
The score can be increase or decreased using the respective functions. To further handle how values are processed, you can choose how a score increase should be handled.
This makes it possible to visualize hitting a target in multiple different ways simultaneously, i.e. count its points and count the hits.

## Static Properties

- `HashSet<ScoreManager> GlobalScoreManagers`: *(Readonly)* Unique set of ScoreManagers accessible from a global scope. To add a score manager, set '_registerAsGlobal' of the respective component to true.

## Static Methods

- `void RegisterScoreMangerGlobally(ScoreManager manager)`: Registers a ScoreManager to be globally accessible.
- `void UnegisterScoreMangerGlobally(ScoreManager manager)`: Unregisters a ScoreManager from being globally accessible.
- `ScoreManager[] MergeWithGlobalManagers(ScoreManager manager)`: Combines a singe ScoreManager with the GlobalScoreManagers, returning a list without duplicates.
- `ScoreManager[] MergeWithGlobalManagers(IEnumerable<ScoreManager> managers)`: Combines ScoreManagers with the GlobalScoreManagers, returning a list without duplicates.
- `int HandleScoreDelta(int scoreDelta, ScoreDeltaHandling handling)`: Processes a raw value according to the rules of the provided ScoreDeltaHandling.

## Members

### Public Properties

- `int Score`: *(Readonly)* Current score displayed. Default: `0`

### Editor Properties

- `int _stepSize`: How fast the score in-/decreases per default. Default: `1`
- `ScoreDeltaHandling _alterScoreHandling`: Values are processed when the score is altered via AlterScore().
- `ScoreDeltaHandling _increaseHandling`: Values are processed when the score is increased.
- `ScoreDeltaHandling _decreaseHandling`: Values are processed when the score is decreased.
- `bool _allowNegative`: If the score can be negative.
- `bool _registerAsGlobal`: If enabled, the score manager will be globally accessible as part of the 'GlobalScoreManagers'.
- `TMP_Text _scoreText`: Reference to the text displaying the score.

### Public Methods

- `void AlterScore(bool increase)`: Increases or decreases the score by the default step size.
- `void AlterScore(int points, bool increase)`: Increases or decreases the score by the provided step size.
- `void IncreaseScore()`: Increase the score by the default amount.
- `void IncreaseScore(int amount)`: Increase the score by the provided amount.
- `void DecreaseScore()`: Decrease the score by the default amount.
- `void DecreaseScore(int amount)`: Decrease the score by the provided amount.
- `void ResetScore()`: Resets the score back to zero.

## Events

- `UnityEvent OnStarted`: Emitted when the game is started.
- `UnityEvent OnEnded`: Emitted when the game is finished.
- `UnityEvent<int> OnFinalScore`: Emitted with the final score when the game finished.

## Enums

- `ScoreDeltaHandling`: Describes how a score delta is handled. If the **processed** value is added/subtracted depends on the function called (increase vs decrease).
    Can be either `Raw` (allows adding or subtracting negative values), `Absolute` (added/subtracted values will be absolute), `Count` (+/-1) or `Ignore` (+/-0)