# Animation Skip

*class in ExPresSXR.Misc.Animations / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Skips the animation of an animation and fading the rigs visibility during that time.

## Members

### Editor Properties

- `Animator _animator`: Animator to check if finished.
- `string _animationName`: Name of the animation to be skipped.
- `ExPresSXRRig _rig`: Rig to fade before skipping.
- `float _fadeDuration`: Duration of the fade.

## Events

- `UnityEvent OnFullyFaded`: Emitted when the rig is fully faded and the animation gets skipped.