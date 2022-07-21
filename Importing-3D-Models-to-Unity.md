# Importing 3D Models to Unity

Models for Unity can be found in the asset store and on hundreds of places in the internet. These can usually be dragged and dropped into Untiy and are already ready to use. if you are new or inexperienced this might be a valid option as 3D modelling even simple shapes can be really hard.  
If you decide to create your own models like when [Scanning Objects to use in 3D](REF:TODO) there are some things that need to be accounted for.

## Converting Object Types

Unity uses the most common files `.fbx`, `.3ds` and `.obj` files. It can import other files, like blender-files, but these will usually be converted internally to `fbx`.
This is why it is recommended to convert the models directly to `fbx` using a §D modeling application like `blender`. The following examples refer to `blender` but work similar in other applications.  
These application support more file types and can convert them to `fbx`, via "File > Export > FBX".

Here are some this you will need to do before exporting:

- Do not scale the mesh: The scale of the object should be (1, 1, 1).
- Different axis names: Be aware that the axis in `blender` and Unity are named different. E.g. the up-direction is `z` and `y` respectively. The default forward direction in blender is positive `y`.
- Planes are one sided: Planes and other faces are rendered from both sides in `blender`. Unity only renders the face from one side (in direction of it#s normal vector). To fix this either flip the faces if possible or duplicate and the flip the face.
- Recalculate Outside Normals: The normals might face the wrong ways when creating models. This results in some faces not being rendered as it faces the wrong way. To fix this select the object, go to edit mode, select all edges and go to "Mesh > Normals > Recalculate Outside"
- Convert Materials: Tutorials in `blender` are not fully compatible with Unity. You have the option to create and assign your materials in Unity or bake your Textures as described [here](https://www.youtube.com/watch?v=ZmZDFdeneoo&ab_channel=ecrax).
- One Mesh per Material: Be aware that you'll might need to split the mesh depending on the material. E.g. one mesh for a windows's frame, one for the handle and one for the glass.
- To assigning materials to an model in Unity it must be dragged into the Scene view. Then apply the materials per drag and drop. When all have been assigned drag the prefab from the "Hierarchy"-tab back to the File System and create a "Prefab **Variant**"
- here are some more tutorials that might come in handy when creating models for a room as described in the [Room Creation Tutorial](TODO: Ref): [Create Windows](https://www.youtube.com/watch?v=g5msW52JAPw&ab_channel=TheCGEssentials), [For Creating Window Handles](https://www.youtube.com/watch?v=SKxP6RwHvIg&ab_channel=zerobio), [The Mirror Tool](https://www.youtube.com/watch?v=hApTsY4im8c&ab_channel=Jayanam) and [General Export](https://all3dp.com/2/blender-to-unity-how-to-import-blender-models-in-unity/).
