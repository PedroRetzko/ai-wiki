# Delay Timer

*class in ExPresSXR.Misc.Timing / Extends ExPresSXR.Misc.Timing.Timer*  
*Component added via Component Menu*

## Description

A simple component that acts as a timer that will signal upon timeout.

## Members

### Public Properties

- `float startDelay = DEFAULT_WAIT_TIME`: Delay until the timer stats. Must be greater than 0.0f.
- `float remainingDelay`: Returns the remaining time of the timer. If the timer is was not started or timed out, the value will be the value of TIMER_INACTIVE_WAIT_TIME.
- `override bool running`: If the timer is actively is counting down, meaning it was started and is not paused.

### Public Methods

- `override void FixedUpdate()`: Updates the timer and delay.
- `override void StartTimer(float duration = -1.0f)`: (Re-)starts the timer with duration, setting waitTime in the process. If duration is <= 0.0f the value of waitTime is used.
- `virtual void StartTimer(float duration = -1.0f, float delay = -1.0f)`: (Re-)starts the timer with duration, setting waitTime in the process. If duration is <= 0.0f the value of waitTime is used.
- `override void StopTimer()`: Stops and resets the timer whilst not emitting the timeout event.
- `virtual void HandleDelayTimeout()`: Handles the timers delay timeout, invoking the event.

### Events

- `UnityEvent OnDelayTimeout`: Event that is triggered when the timer times out.

## Constants

- `float DEFAULT_DELAY = 0.0f`: Default delay time.