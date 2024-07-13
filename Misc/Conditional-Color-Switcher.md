# Conditional Color Switcher

*class in ExPresSXR.Misc / Extends ExPresSXR.Misc.ColorSwitcher*  
*Component added via Component Menu*

## Description

Extends the color switcher with the option to determine to which material should be switched. This can prevent bugs if multiple ColorSwitchers might interfere with each other.

## Members

### Public Properties

- `bool _switchToOriginal`: Setting this bool controls if 'SwitchMaterialWithBool()' switches to the original or alternative material.


### Public Methods

- `void SwitchMaterialWithBool()`: Switches materials to either the original or alternative material according to 'SwitchToOriginal'.