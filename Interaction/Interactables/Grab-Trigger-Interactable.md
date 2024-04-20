# Grab Trigger Interactable

*class in ExPresSXR.Interaction / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable*  
*Creatable via ExPresS XR/Interaction/Grab Trigger Interactable*

## Description

A Grab Interactable that will highlight interactions by chaining its material when being hovered.  

**Attention**: The XRBaseInteractable does not add Collder-Components that are set as triggers. If you are using some, set them (and all other colliders) manually in the editor, otherwise your interactable will NOT work!

## Members

### ProtectedProperties

- `Material _hoveredMaterial`: The Material used to highlight the hover state.
- `Material _originalMaterial`: The Material initially set.
- `Renderer _renderer`: Used internally to change the materials

### Protected Methods

- `void ChangeToHoverMaterial(HoverEnterEventArgs args)`: Changes the material to the hovered material.
- `void ChangeToOriginalMaterial(HoverEnterEventArgs args)`: Changes the material to the original material.