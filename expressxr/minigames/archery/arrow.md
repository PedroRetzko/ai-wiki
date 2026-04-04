# ExPresSXR.Minigames.Archery.Arrow Namespace

## Summary

Classes for the arrow system of archery minigame.


## Classes

|Name|Description|
|:---|:---|
|[Arrow](./expressxr.minigames.archery.arrow.arrow.md)|Implements an arrow that can be shot, pooled and sticks on impact. For a nice arch when shooting an arrow it is recommended to add two rigid bodies to the GameObject. One at the feathered end and one at the tip. To detect hits, a [HitDetector](Hit-Detector) is needed.|
|[HitDetector](./expressxr.minigames.archery.arrow.hitdetector.md)|A proxy component that allows passing a collision to another object. In this cased used to pass collision of only the arrows tip.|

## Interfaces

|Name|Description|
|:---|:---|
|[IShootable](./expressxr.minigames.archery.arrow.ishootable.md)|Represents an object that can be shot.|

