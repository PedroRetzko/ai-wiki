# Line Target

*class in ExPresSXR.Minigames.Archery.TargetSpawner.Line / Extends ExPresSXR.Minigames.Archery.TargetSpawner.Line.Target*  
*Component added via Component Menu*

## Description

A target that is spawned by a [LineSpawner](LineSpawner) allowing easier setup and access to its despawn collider.

## Members

### Public Properties

- `GameObject DespawnColliderObject`: *(Readonly)* Reference to the GameObject gets detected by a collision detector to despawn this target.


### Editor Properties

- `ObjectContinuousMove _continuousMove`: Reference to the ObjectContinuousMove driving this target.
- `Image _image`: Reference to the image for showing the targets visuals.


### Public Methods

- `void Setup(bool goodTarget, float speed, Vector3 direction, Sprite sprite)`: Sets up this target.