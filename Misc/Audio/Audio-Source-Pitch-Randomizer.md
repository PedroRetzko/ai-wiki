# Audio Source Cancel Group

*class in ExPresSXR.Misc.Animations / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Manipulates the pitch (tone height) of an AudioSource to make playing the same sound less monotonous.

## Members

### Editor Properties

- `AudioSource _audioSource`: Audio Source affected.
- `float _minPitch`: Minimum possible pitch (inclusive). Default: `0.95f`
- `float _maxPitch`: Maximum possible pitch (exclusive). Default: `1.05f`

### Public Methods

- `void RandomizePitch()`: Randomizes the pitch of the audio source.