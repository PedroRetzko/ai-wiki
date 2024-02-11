# Score Display

*class in ExPresSXR.Minigames.CoinThrow / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Detects hits of Rigidbodys with a CoinReset-Component

## Members

### Editor Properties

- `int _score`: Score if hit.

### Public Properties

- `bool detectHits`: If hits should be detected.

## Events

- `OnHitInfo`: Emitted when a hit from a Rigidbodys with a CoinReset-Component is detected.
- `OnHit<int>`: Same as `OnHitInfo` but passing `_score`.