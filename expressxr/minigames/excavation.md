# ExPresSXR.Minigames.Excavation Namespace

## Summary

Classes for a minigame for excavating objects using a bruhs.


## Classes

|Name|Description|
|:---|:---|
|[ColorChannel](./expressxr.minigames.excavation.colorchannel.md)|A component that allows drawing on an excavation area.   This is done by casting a raycast in the local *up* direction of this component. If it hits an excavation area, it will automatically draw on it with a strength relative to the distance.|
|[ExcavationArea](./expressxr.minigames.excavation.excavationarea.md)|Make sure that the mesh you are using is **NOT** convex and in the import settings of the meshes's model (fbx, gltf, ...) "Read/Write" is enabled! If you don't do it, it will work in the editor but not in the build.|
|[ExcavationBrush](./expressxr.minigames.excavation.excavationbrush.md)|A component that allows drawing on an excavation area.  This is done by casting a raycast in the local *up* direction of this component. If it hits an excavation area, it will automatically draw on it with a strength relative to the distance.|
|[ExcavationGame](./expressxr.minigames.excavation.excavationgame.md)|The main game logic of a brush-based excavation game.|
|[ExcavationZone](./expressxr.minigames.excavation.excavationzone.md)|Represents a completion target of the excavation game. Consisting of a set of positions  that must be uncovered for at least `_completionValue` percent on average.|

