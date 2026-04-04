# ButtonToggler

Class in [ExPresSXR.Misc](./expressxr.misc.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows toggling the state of a ui button for supporting on the fly toggleMode.


```csharp
public class ButtonToggler : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnToggleChanged](./expressxr.misc.buttontoggler.ontogglechanged.md)|Emitted when the toggle state changes, providing the toggle pressed state.|

## Methods

|Name|Description|
|:---|:---|
|[ToggleButton()](./expressxr.misc.buttontoggler.togglebutton.md)|Toggles the buttons pressed state. Fails if `_connectToClick` is disabled, to prevent multiple toggles.|

## Properties

|Name|Description|
|:---|:---|
|[ConnectToClick](./expressxr.misc.buttontoggler.connecttoclick.md)|If enabled, will attempt to connect to the 'onClick' event of the button. Do not call ToggleButton in this case!|
|[Pressed](./expressxr.misc.buttontoggler.pressed.md)|If the button should be considered pressed (toggledDown) or not (toggledUp).|

