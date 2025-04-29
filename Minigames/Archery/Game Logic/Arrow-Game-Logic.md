# Arrow Game Logic

*class in ExPresSXR.Minigames.Archery.GameLogic / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Implements the basic logic of an arrow game, starting the timer, registering the score managers and starting the spawners.

## Members

### Editor Properties

- `float _duration`: Duration of the game after started.
- `ScoreManager _scoreManager`: Reference to the Display of the Score with the ScoreCounter script.
- `Target[] _targets`: Targets that get associated automatically with the score manager.
- `TargetSpawnerBase[] _spawners`: Spawners automatically controlled and associated with the score manager.
- `Timer _timer`: Reference to the Display of the Counter with the Counter script.
- `AudioClip _startSound`: Sound played at the start of the game.
- `AudioClip _endSound`: Sound played at the end of the game.
- `HitDetector _arrowTip`: Tip of the arrow used to detect collisions of the tip only.
- `AudioSource _audioSource`: Audio source used to play the hit sounds.

### Public Methods

- `void StartArrowGame()`: (Re)-starts the game.
- `void StopArrowGame()`: Stops the game.

## Events

- `UnityEvent OnStarted`: Emitted when the game is started.
- `UnityEvent OnEnded`: Emitted when the game is finished.
- `UnityEvent<int> OnFinalScore`: Emitted with the final score when the game finished.