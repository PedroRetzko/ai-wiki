# Score Manager

*class in ExPresSXR.Minigames.Archery.GameLogic / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Implements the basic logic of an arrow game, starting the timer, registering the score managers and starting the spawners.

## Static Properties

- `HashSet<ScoreManager> GlobalScoreManagers`: *(Readonly)* Unique set of ScoreManagers accessible from a global scope. To add a score manager, set '_registerAsGlobal' of the respective component to true.

## Static Methods

- `void RegisterScoreMangerGlobally(ScoreManager manager)`: Registers a ScoreManager to be globally accessible.
- `void UnegisterScoreMangerGlobally(ScoreManager manager)`: Unregisters a ScoreManager from being globally accessible.
- `ScoreManager[] MergeWithGlobalManagers(ScoreManager manager)`: Combines a singe ScoreManager with the GlobalScoreManagers, returning a list without duplicates.
- `ScoreManager[] MergeWithGlobalManagers(IEnumerable<ScoreManager> managers) `: Combines ScoreManagers with the GlobalScoreManagers, returning a list without duplicates.

## Members

### Public Properties

- `int Score`: Current score displayed. Default: `0`

### Editor Properties

- `int _stepSize`: How fast the score in-/decreases per default. Default: `1`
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