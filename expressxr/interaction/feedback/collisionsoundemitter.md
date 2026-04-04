# CollisionSoundEmitter

Class in [ExPresSXR.Interaction.Feedback](./expressxr.interaction.feedback.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


This Component plays a sound when a collision is detected on it's GameObject. Collisions tagged with 'Player' will be ignored."
It can be used to play a sound when Interactables are dropped on the ground.


```csharp
public class CollisionSoundEmitter : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[StartNoAudioWaitTime()](./expressxr.interaction.feedback.collisionsoundemitter.startnoaudiowaittime.md)|Prevents collision sounds for the duration of `_initialSilenceDuration` seconds.  Will have no effect if `_initialSilenceDuration` is less or equal to zero.|

## Properties

|Name|Description|
|:---|:---|
|[AudioSource](./expressxr.interaction.feedback.collisionsoundemitter.audiosource.md)|The AudioSource used to play the provided 'dropSound'. If none is provided the current GameObject is searched for an AudioSource-Component.|
|[CollisionSound](./expressxr.interaction.feedback.collisionsoundemitter.collisionsound.md)|The sound played when a collision is detected.|
|[RequireAudioCompletion](./expressxr.interaction.feedback.collisionsoundemitter.requireaudiocompletion.md)|Prevents playing the sound again if it is already played. Good for longer sound samples.|

