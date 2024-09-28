# Importing 3D Models to Unity

Models for Unity can be found in the asset store and in hundreds of places on the internet. These can usually be dragged and dropped into Unity and are already ready to use. If you are new or inexperienced this might be a valid option as 3D modelling even simple shapes can be really hard.  
If you decide to create your own models, like when [Scanning Objects to use in 3D](/eisclimber/ExPresS-XR/wiki/Converting-Real-World-Objects-to-3D-Models) there are some things that need to be accounted for.

## Converting Object Types

Unity uses the most common files, like `.fbx`, `.3ds` and `.obj. It can import other files, like Blender files, but these will usually be converted internally to `fbx`.
This is why it is recommended to convert the models directly to `fbx` using a §D modeling application like `blender`. The following examples refer to `blender` but work similarly in other applications.  
These applications support more file types and can convert them to `fbx`, via "File > Export > FBX".

Here are some things you will need to consider before exporting:

- Do not scale the mesh or apply the transform in your modeling Software. Make sure the scale of the object is (1, 1, 1).
- Different axis names: Be aware that the axis in `blender` and Unity are named differently. I.e., the up-direction is `z` and `y` respectively. The default forward direction in Blender is positive `y`.
- Planes are one-sided: Planes and other faces are rendered from both sides in Blender. Unity only renders the face from one side (in the direction of its normal vector). To fix this, either flip the faces if possible or duplicate and the flip the face.
- Recalculate Outside Normals: The normals might face the wrong ways when creating models. This results in some faces not being rendered correctly, as they face the wrong way. To fix this, select the object, go to edit mode, select all edges and go to "Mesh > Normals > Recalculate Outside"
- Copy Texture-Materials: When using simple Textures as Material Input with `.fbx` and `.blend`-Files, they will be missing in Unity. To circumvent this, in Blender, go to `File > External Data > Unpack All Into Files` and select the first option to create a folder along your `.blend`-File containing all the materials.  
Then choose `File > External Data > Pack All Into .blend` to add them into the `.blend`-File and Export the Model as `.fbx` as normal. If you are exporting an FBX-Model this should already do the trick. If you want more control or are using a `.blend`-File there are a few more steps to take. Also, sometimes the FBX-Import does not work, so you will also have to do the next steps.     
Drag the Model *AND the folder containing the unpacked Textures* into Unity. On the model, click `Extract Materials` to allow editing of the model's Materials. Assign the Textures to their respective slot in the Materials Inspector (e.g. BaseMap, Normals, ...).  
A full Video-Tutorial can be found [here](https://www.youtube.com/watch?v=sZ8lvoUtGYg&ab_channel=TheRealTimeEssentials).
- Convert Complex Shader-Materials: Materials in Blender are not fully compatible with those Unity. You have the option to recreate your Materials in Unity or bake the Blender Materials to Textures as described [here](https://www.youtube.com/watch?v=ZmZDFdeneoo&ab_channel=ecrax) and proceed like Copying Texture-Materials.
- One Mesh per Material: Be aware that you'll might need to split the mesh depending on the material. E.g. one mesh for a window's frame, one for the handle, and one for the glass.
- To assign materials to a model in Unity, it must be dragged into the Scene view. Then apply the materials per drag and drop. When all have been assigned, drag the prefab from the "Hierarchy"-tab back to the File System and create a "Prefab **Variant**"
- Here are some more tutorials that might come in handy when creating models for a room, as described in the [Room Creation Tutorial](/eisclimber/ExPresS-XR/wiki/Room-Creation):   
[Create Windows](https://www.youtube.com/watch?v=g5msW52JAPw&ab_channel=TheCGEssentials), [For Creating Window Handles](https://www.youtube.com/watch?v=SKxP6RwHvIg&ab_channel=zerobio), [The Mirror Tool](https://www.youtube.com/watch?v=hApTsY4im8c&ab_channel=Jayanam) and [General Export](https://all3dp.com/2/blender-to-unity-how-to-import-blender-models-in-unity/).
