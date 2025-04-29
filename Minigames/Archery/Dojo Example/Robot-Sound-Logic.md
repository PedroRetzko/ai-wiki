# Robot Sound Logic

*class in ExPresSXR.Minigames.Archery.DojoExample / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

A helper component managing the audio logic of the Kyudojo example scene.

## Members

### Public Properties

- `float PullStrength`:*(Readonly)* Current pull strength. For debugging.

### Editor Properties

- `AudioClip _welcomeMessage`: Welcome message played at the start.
- `float _welcomeMessageDelay`: Delay of the welcome message after starting. Default: `10.0f`
- `AudioClip _kyudoExplanation`: Kyudo explanation played shortly after the welcome message.
- `float _kyudoExplanationDelay`: Delay of the welcome message after finishing the welcome message. Default: `2.0f`
- `AudioClip _heySound`: The sound played when the robot is hit by an object.
- `AudioSource _audioSource`: AudioSource used to play the sounds.