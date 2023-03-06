# Timer

*class in ExPresSXR.Experimentation.Timing / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

A simple component that acts as a timer that will signal uppon timeout.

## Members

### Public Properties

- `float _waitTime = DEFAULT_WAIT_TIME`: How long the timer takes to timeout. Must be greater than 0.0f.
- `bool autoStart`: If true, will start the timer during OnAwake().
- `bool oneShot`: If false, the timer will restart after timeout.
- `float remainingTime`: Returns the remaining time of the timer. If the timer is not running the value will be the value of TIMER_INACTIVE_WAIT_TIME.

### Public Methods

- `void StartTimer(float duration = -1.0f)`: (Re-)starts the timer with duration, setting waitTime in the process. If duration is <= 0.0f the value of waitTime is used.
- `void PauseTimer(bool paused)`: Pauses the timer, maintaining it's current waitTime
- `void StopTimer()`: Stops and resets the timer whilst not emitting the timeout event

### Events

- `UnityEvent OnStarted`: Event that is triggered when the timer was started.
- `UnityEvent OnTimeout`: Event that is triggered when the timer times out.

## Constants

- `float TIMER_INACTIVE_WAIT_TIME = -1.0f`: Value of `remainingTime` when the timer is not active.
- `float DEFAULT_WAIT_TIME = 1.0f`: Default wait time.

