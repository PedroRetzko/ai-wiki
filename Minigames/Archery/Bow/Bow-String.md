# Bow String

*class in ExPresSXR.Minigames.Archery.Bow / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable*  
*Component added via Component Menu*

## Description

An interactable that can be grabbed that will visualized a bowstring.
It will calculate the strength the bow will be drawn (linear between two points) and visualize it via a LineRenderer.

## Members

### Public Properties

- `float PullStrength`:*(Readonly)* Current pull strength. For debugging.

### Editor Properties

- `Transform _startPosition`: Start position of the draw. I.e. minimal draw position.
- `Transform _endPosition`: End position of the draw. I.e. maximal draw position.
- `Transform _anchor`: Anchor for the arrow and bend point on the line.
- `LineRenderer _lineRenderer`: LineRender representing the bow string.
- `GameObject _arrowLoaded`: Reference for the loaded arrow visuals.
- `AudioClip _pullStringSound`: Pull string sound.
- `AudioSource _audioSource`: AudioSource to play the pull sound.
- `bool _autoShot`: Will shoot arrows automatically. For debugging.
- `float _autoShotFrequency`: Time of arrows shot automatically, if enabled. For debugging. Default: `1.0f`

### Protected Methods

- `override void Awake()`: Loads the required component and evaluates the LineRenderers setup.
- `override void OnEnable()`: Start auto shooting if enabled.
- `override void OnDisable()`: Stop auto shooting if enabled.
- `override void OnSelectEntered(SelectEnterEventArgs args)`: Shows the drawn arrow and plays the draw sound.
- `override void OnSelectExited(SelectExitEventArgs args)`: Resets the visuals and emits the string released event with the given strength.
- `override void ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase updatePhase)`: Update the current pullStrength and visuals of the bow string.

## Events

- `UnityEvent<float> OnStringReleased`: Emitted when the string is released.