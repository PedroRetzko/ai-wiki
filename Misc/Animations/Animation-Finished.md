# Animation Finished

*class in ExPresSXR.Misc.Animations / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Checks if an animator is finished playing a certain animation and emits an event if that is the case.

## Members

### Editor Properties

- `Animator _animator`: Animator to check if finished.
- `string _animationName`: Name of the animation to be checked.

## Events

- `UnityEvent OnAnimationFinished`: Emitted if the animator completes the animation with the given name.