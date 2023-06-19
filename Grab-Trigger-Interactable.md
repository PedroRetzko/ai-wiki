# Grab Trigger Interactable

*class in ExPresSXR.Interaction / Extends UnityEngine.XR.Interaction.Toolkit.XRBaseInteractable*  
*Component added via Component Menu*

## Description

A Grab Interactable that will highlight interactions by chaning its material when being hovered.

## Members

### ProtectedProperties

- `Material _hoveredMaterial`: The Material used to highlight the hover state.
- `Material _originalMaterial`: The Material initially set.
- `Renderer _renderer`: Used internally to change the materials

### Protected Methods

- `void ChangeToHoverMaterial(HoverEnterEventArgs args)`: Changes the material to the hovered material.
- `void ChangeToOriginalMaterial(HoverEnterEventArgs args)`: Changes the material to the originalmaterial.