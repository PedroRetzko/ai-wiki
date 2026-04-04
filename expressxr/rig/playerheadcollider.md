# PlayerHeadCollider

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Detects collisions of an `ExPresS XR Rig`s camera.
It can optionally push the rig back to prevent clipping inside objects (this may be weird though) and/or display vignette effect of an `ScreenCollisionIndicator` when collisions occur.


```csharp
public class PlayerHeadCollider : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[CollisionPushbackEnabled](./expressxr.rig.playerheadcollider.collisionpushbackenabled.md)|If true the players camera will be pushed back.|
|[OnCollisionEnded](./expressxr.rig.playerheadcollider.oncollisionended.md)|Will be invoked once when a collision with wall ends.|
|[OnCollisionStarted](./expressxr.rig.playerheadcollider.oncollisionstarted.md)|Will be invoked once when the first collision with a wall occurs. Gets reset when no collision is detected anymore.|

## Properties

|Name|Description|
|:---|:---|
|[MaxFadeDuration](./expressxr.rig.playerheadcollider.maxfadeduration.md)|The duration till the screen fade reaches it's max occlusion in seconds. Should be greater than 0 to prevent visual bugs. Default: 0.5s|
|[PushbackAnchor](./expressxr.rig.playerheadcollider.pushbackanchor.md)|The anchor that is moved when collisions occur. Should have a CharacterController-Component to read the player's height. Usually should be set to the ExPresSXRRig or XROrigin.|
|[ScreenCollisionIndicator](./expressxr.rig.playerheadcollider.screencollisionindicator.md)|Screen collision indicator used to indicate collisions.|
|[ShowCollisionVignetteEffect](./expressxr.rig.playerheadcollider.showcollisionvignetteeffect.md)|If true the players cameras corner will be faded.|

