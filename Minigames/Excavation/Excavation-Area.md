# Excavation Area

*class in ExPresSXR.Minigames.Excavation / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Represents an model whos surface can be excavated (i.e. visually indented) using some sort of a brush. This is achieved by using a height map that gets manipulated by collisions of the object with a brush.

**Attention** 

Collisions are translated to UV positions to be able to manipulate the texture. You need to make sure that you have properly UV mapped models without any overlaps.
You also need to make sure that the mesh you are using is **NOT** convex and in the import settings of the meshes's model (fbx, gltf, ...) *"Read/Write"* is enabled! If you don't do it, it will work in the editor but not in the build. This is because Unity will internally change the model which breaks the UV mapping.  

To test drawing you can create a camera and draw on the model using the mouse if the game is running in the editor. This does not work with the camera of an XR rig. Running Unity in stereoscopic mode will mess things up, so make sure to **disable SteamVR, ... during testing**.    
You can also display what has been drawn by enabling `_debugDrawTexture`.

## Members


### Editor Properties

- `int _detailLevel`: The detail level of the source RenderTexture. The resulting size of the texture is 2^{_detailLevel}, i.e. a value of 10 equals 2^10 = 1024 pixels. Default: `10`
- `Shader _drawShader`: Shader used for drawing. You can use the ExcavationDrawShader in the shader folder of ExPresS XR.
- `Renderer _renderer`: Renderer holding the excavation material.
- `bool _debugDrawTexture`: Draws a texture at the top left of the screen when playing via the editor showing the texture with the current state of the excavation mask texture.

### Public Methods

- `void ExcavateAt(Vector2 pos, Color color, float brushSize)`: Excavates at a position by adjusting the parameters of the draw shader and drawing it to the texture that is used as depth map of the areas material.
- `void GetAvgColors(int _granularity, Action<AsyncGPUReadbackRequest> callback)`: Returns the average color of the splatMap. *THIS IS INSANELY EXPENSIVE AS THE GPU AND CPU NEED TO SYNC! CALL SPARINGLY!!!*