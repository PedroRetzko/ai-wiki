# ExcavationArea

Class in [ExPresSXR.Minigames.Excavation](./expressxr.minigames.excavation.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Make sure that the mesh you are using is **NOT** convex and in the import settings of the meshes's model (fbx, gltf, ...) "Read/Write" is enabled!
If you don't do it, it will work in the editor but not in the build.


```csharp
public class ExcavationArea : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[ExcavateAt(Vector2,Color,float)](./expressxr.minigames.excavation.excavationarea.excavateat.md)|Excavates at a position by adjusting the parameters of the draw shader and drawing it to the texture that is used as depth map of the areas material.|
|[GetAvgColors(int,Action<AsyncGPUReadbackRequest>)](./expressxr.minigames.excavation.excavationarea.getavgcolors.md)|Returns the average color of the splatMap. THIS IS INSANELY EXPENSIVE AS THE GPU AND CPU NEED TO SYNC! CALL SPARINGLY!!!|

