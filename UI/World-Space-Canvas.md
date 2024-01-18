# World Space Canvas

*No Script*  
*GameObject instantiable via ExPresS XR/UI/World Space Canvas*

## Description

This is not a extra script. It is just the default [`Canvas`](https://docs.unity3d.com/ScriptReference/Canvas.html) set to `RenderMode.WorldSpace` and added XR UI Raycast support from the Unity's XR Toolkit.

If the Canvas should not be able to be interacted with (e.g. show no interaction ray), remove the `GraphicRaycaster`- and `Tracked Device Graphic Raycaster`-Component from the Canvas. Alternatively choose the `World Space Canvas (Not Interactable)`.  
If only some Children/Components should not react to UI interaction disable the `Raycast Target`-Property.  
