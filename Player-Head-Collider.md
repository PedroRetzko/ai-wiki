# Player Head Collider

*class in ExPresSXR.Rig / Extends MonoBehavior*

## Description

Detects collisions of an `ExPresS XR Rig`s camera.
It can optionally push the rig back to prevent clipping inside objects (this may be weird though) and/or display vignette effect of an `ScreenCollisionIndicator` when collisions occur.

## Members

### Editor Properties

- `Vector3 _colliderSize`: Size of the `SphereCollider` to detect collisions with the head.

### Public Properties

- `bool collisionPushbackEnabled`: If enabled, will push back the `pushBackAnchor` when collisions are detected.
- `bool showCollisionVignetteEffect`: If enabled, will show the vignette effect of an `ScreenCollisionIndicator` when collisions occur.
- `bool ignoreGrabbedForVignette`: If enabled, GrabInteractables held by the player will be ignored when showing the collision vignette.
- `GameObject pushbackAnchor`: The Transform that is pushed back to prevent collisions and clipping into walls.
- `float maxFadeDuration`: How long in seconds the vignette effect of the `ScreenCollisionIndicator` takes to reach it's maximum opacity.
- `LayerMask _layerMask = 1;`: Physics Layers used to detect collisions. Default-Layer: 1 = Default.

### Events

- `UnityEvent OnCollisionStarted`: Emitted when a collision with the head is first detected.
- `UnityEvent OnCollisionEnded`: Emitted when a collision with the head ended.

## Constants

- `float FLOOR_DISTANCE_THRESHOLD`: Distance on which the rig is to be considered on the ground and will not be pushed to the floor.