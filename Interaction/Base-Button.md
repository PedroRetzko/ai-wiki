# Base Button

*class in ExPresSXR.Interaction / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable*  
*GameObject instantiable via ExPresSXR/Buttons/...*

## Description

Implements a basic 3D button that can be physically pressed in VR. It may be used as base class to extend on the behavior.  

The button can be disabled and used as toggle by setting the respective booleans to true.  
Also the button press can be augmented with sounds for pressing and releasing the buttons.  

It features two anchors for the base and the push anchor:

- The base anchor stays in place as it acts as the base of the button.
- The push anchor will move when being pushed, so anything that should move when being pushed can be a child of this, e.g. the button cap.  

It also hold a collider which is used to determine if the button should be pressed which can be customized to fit the objects in the anchor by changing `colliderSize`.  

There are a multitude of Events to listen to including for being pressed, released, reset and having inputDisabled. Note that there are separate Events for toggleMode and normalMode, that are emitted exclusively in these modes. Meaning `OnPressed` will **NOT** be triggered if `toggleMode = true` but instead `OnTogglePressed`.  

A set of buttons can be instantiated via the context menu. To create a custom button it is recommended starting with the empty button prefab.  

In order to change color, a `ColorSwitcher`-Component can be added to components of the push anchor and be connected with the `OnPressed` and `OnReleased` (and/or `OnTogglePressed` and `OnToggleReleased`) signals to change colors. For reference have a look on the instantiable button prefabs (except the empty one).  

For testing button pressed in the editor the ContextMenu of the Button has options to emit the pressed events manually.

## Members

### Editor Properties

- `float _yMin`: The maximum y-coordinate (local transform) for the button's press anchor (= button's "up"-position)
- `float _yMax`: The minimum y-coordinate (local transform) for the button's press anchor (= button's "down"-position)
- `AudioSource _defaultAudioPlayer`: AudioPlayer used to play sounds that is used to play the provided AudioClips when the button is pressed or released.

### Public Methods

- `void PlayPressedSound()`: Plays the `pressedSound`, if assigned.
- `void PlayReleasedSound()`: Plays the `releasedSound`, if assigned.
- `void PlayToggledDownSound()`: Plays the `toggledDownSound`, if assigned.
- `void PlayToggledUpSound()`: Plays the `toggledUpSound`, if assigned.

### Public Properties

- `bool inputDisabled`: If enabled, the button will refuse input and will stay in the up-position.
- `bool toggleMode`: If enabled, the button will be in toggle mode and stay in the up or down position after being pressed.
- `AudioClip pressedSound`: Sound played when the button is NOT in toggle mode and pressed down.
- `AudioClip releasedSound`: Sound played when the button is NOT in toggle mode and is released.
- `AudioClip toggledDownSound`: Sound played when the button is in toggle mode and is toggled from the up to the down position.
- `AudioClip toggledUpSound`: Sound played when the button is in toggle mode and is toggled from the down to the up position.
- `Transform baseAnchor`: The GameObject that acts as a parent for all static non-moving parts of the button (e.g. the base).
- `Transform pushAnchor`: The GameObject that acts as a parent for all moving parts of the button (e.g. the button cap).
- `Vector3 colliderSize`: The Size of the box collider component of the `pushAnchor` that determines the area in which presses are detected. It should wrap around the objects in the `pushAnchor`. A common source of error is if set to (0, 0, 0) no pressed will be detected.
- `bool pressed`: *(Readonly)* If the button is currently considered pressed (or toggled down).

### Protected Methods

- `void ResetButtonPress()`: Allows to reset the button press moving it in up-position.
- `void PlaySound(AudioClip clip, AudioSource player = null)`: Plays the provided clip with the provided AudioPlayer. If the player is null, the `_defaultAudioPlayer` will be used.
- `virtual void InternalEmitInputDisabledEvents()`: For internal use only. Re-emits the input disabled signals.

### Events

- `UnityEvent OnInputDisabled`: Event that is triggered when the button is disabled (`inputDisabled = true`).
- `UnityEvent OnInputEnabled`: Event that is triggered when the button is enabled (`inputDisabled = false`).
- `UnityEvent OnPressed`: Event that is triggered when the button pressed down (and `toggleMode = false`).
- `UnityEvent OnReleased`: Event that is triggered when the button released (and `toggleMode = false`).
- `UnityEvent OnTogglePressed`: Event that is triggered when the button toggled down (and `toggleMode = true`).
- `UnityEvent OnToggleReleased`: Event that is triggered when the button toggled up (and `toggleMode = true`).
- `UnityEvent OnButtonPressReset`: Event that is triggered when the button is reset (`ResetButtonPress()` was called).

## Constants

- `float PRESS_PCT`: Default percentage (range 0.0f-1.0f) when a button press is considered down. Default: 0.3 of the total press distance

## Inherited Members

### Protected Methods

- `void Awake()`: Sets up the `BaseButton` and `XRInteractable`. Can be overwritten further, but requires a `base.Awake();` call at the beginning.
- `void OnDestroy()`: Cleans up some listeners at `BaseButton` and `XRInteractable`. Can be overwritten further, but requires a `base.OnDestroy();` call at the beginning.
- `void ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase updatePhase)`: Processes the interactor to detect button interactions. Can be overwritten further, but requires a `base.ProcessInteractable(updatePhase);` call at the beginning.
- `bool IsHoverableBy(IXRHoverInteractor interactor)`: Determines if the Button can be hovered or in this case pressed by an `IXRHoverInteractor`.
