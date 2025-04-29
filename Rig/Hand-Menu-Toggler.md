# Hand Menu Toggler

*class in ExPresSXR.Rig / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Allows toggling a Hand Menu by performing InputActions and attaching it to either hand, so that it moves with it.
The HandMenu itself is a simple UI that can be customized to your likings.  

The menu can either be toggled on and of or be closed automatically. When using the input action of another hand, the menu will always open on the other hand first.  

For opening it it is recommended to use `XRI LeftHand Interaction/Hand Menu` and `XRI RightHand Interaction/Hand Menu`.

## Members

### Editor Properties

- `Canvas _menuCanvas`: Menu canvas to be shown, i.e. the HandMenu.
- `float _autoToggleOffDelay`: How long the menu stays open. Values less or equal to zero will keep it open until toggled off. Default: `5.0f`
- `float _autoToggleOffDelay`: How long the menu stays open. Values less or equal to zero will keep it open until toggled off.
- `Transform _leftHandAttach`: Attach transform for the left hand side.
- `Transform _rightHandAttach`: Attach transform for the right hand side.
- `InputActionReference[] _menuLeftToggleActions`: InputActions that toggle the menu for the left side.
- `InputActionReference[] _menuRightToggleActions`: InputActions that toggle the menu for the right side.

### Public Properties

- `bool LeftHandSide`: Whether or not the menu is attached on the left side or the right. Changing it will only affect the attach, but keep the hand menus active status.
- `bool ShowMenu`: Whether or not the menu is shown.

### Public Methods

- `void ToggleMenu()`: Toggles the hand menu on and off on the right hand.
- `void ToggleMenu(bool leftHandSide)`: Toggles the hand menu on and off on either the left or right hand.
