# Color Switcher

*class in ExPresSXR.Misc / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Switches the Material/Color of a GameObject between the original material and an alternative Material.

Optionally the material switches can be performed for a set amount of time and then switched back or simply be toggled.

## Members

### Public Properties

- `Material alternativeMaterial`: The second material that will be displayed. The first ist the one applied to the GameObject itself.
- `float switchDuration`: How long in seconds a timed switch will be per default.

### Public Methods

- `void ActivateAlternativeMaterial()`: Activates the `alternativeMaterial`.
- `void ActivateOriginalMaterial()`: Activates the original Material.
- `void ToggleMaterial()`: Activates the current Material.
- `void ActivateAlternativeMaterialForASecond()`: Activates the `alternativeMaterial` for a second.
- `void ActivateOriginalMaterialForASecond()`: Activates the original Material for a second.
- `void ToggleMaterialForASecond()`: Toggles the current material for a second.
- `void ActivateAlternativeMaterialForSwitchDuration()`: Activates the `alternativeMaterial` for the duration of `switchDuration`.
- `void ActivateOriginalMaterialForSwitchDuration()`: Activates the original Material for the duration of `switchDuration`.
- `void ToggleMaterialForSwitchDuration()`: Toggles the current Material for the duration of `switchDuration`.
